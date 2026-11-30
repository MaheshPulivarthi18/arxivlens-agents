# Tech design — B-DLQ2: DLQ replay parks records that keep failing

**Author:** backend-engineer · **Ticket:** `agents/tasks/B-DLQ2.md` (Jira KAN-137) · **PRD:** Product OPS-2, §5.3; Technical §5, §8.2 ·
**Builds on:** `docs/design/OPS-H7.md` Q1, Q4–Q7 (read on app `main` = `41956e9`) · **Status:** Approved with conditions 2026-11-29 (pm-lead; see PM decision)

## Problem
A DLQ record whose input is permanently broken (stack: `9999.00001`, corrupt PDF) fails again after every `dlq replay`, and
the consumer writes a new DLQ copy at a new offset each time. The next replay sends it again, so the loop never ends (OPS-H7 Q5, as
built; B-PIPE-1 QA finding 4: 6/0 → 6/1 → 6/2). After this bundle, replay counts how many times an `event_id` has already been
replayed. At N it **parks** the next copy instead of publishing it: the copy is resolved, nothing is published, and the run says so.
`dlq parked` lists parked events, and `dlq unpark` sends one back once its cause is fixed. Covers AC1–AC9 and Docs.

## Approach

### Q1. Identity: `(dlq_topic, event_id)`, where event_id is the replay event_id (agree with the default)
"The same failing event" means the same `event_id` in the same DLQ topic, where `event_id` is what `replayEnvelope` publishes
(`internal/dlq/envelope.go:50-77`). A full envelope keeps its own ID. A raw payload gets `replayID(dlq topic, partition, offset)`.
The ID stays stable from the second cycle on **only if** each DLQ writer stores the bytes it consumed as `original_value`. I checked
both writers on `41956e9`:
- **Go** (`internal/kafka/consumer.go:168-176`): `_ = json.Unmarshal(record.Value, &originalVal)` and `OriginalValue: originalVal`.
  These are the consumed bytes. A value that isn't an object gives nil, which replay resolves as `unreplayable` and never parks.
- **Python** (`services/common/kafka_client.py:102-106`, `build_dlq_payload`): `orig_val = json.loads(original_msg.value()...)`, or
  `{"raw_value": ...}` if the value isn't a dict. Both consumer paths call it with the consumed `msg`: the handler-failure path
  (`_dead_letter`, `:275`) and the undecodable-envelope path (`:227-230`, which also goes through `_dead_letter`).
- **Not a stop.** The `original_msg is None` branch (`:111-117`) writes the caller's `original_value or {}` instead of consumed bytes.
  Its only caller is `tests/test_m4_chaos.py:156`, a test harness. It produces `{}`, which replay resolves as `unreplayable`. No
  production path uses it.

So a raw payload `R` at DLQ offset `o1` is replayed as envelope `E{id = replayID(o1)}`. When `E` fails, the consumer's DLQ copy at `o2`
holds `E` as a full envelope, so it keeps `id = replayID(o1)`. Every later copy does too. Two distinct events for the same paper
(for example a re-crawl after the input was fixed) have different ULIDs, so they are never counted together.

### Q2. Parking rule and threshold (agree; one clarification on dry run)
- **Configured by** `dlq replay --max-replays N`: default **3**, `0` = never park, negative is rejected (exit 1 before the lock).
  The value is passed through `ReplayOptions.MaxReplays`. The zero value of the Go struct means "off", so existing callers and
  tests keep today's behaviour. There is no env var: every other replay setting is a flag.
- **Rule.** For each record that passes the envelope rule and the `--error-type` filter, before `Publish`:
  `replays := store.ReplayCount(topic, event_id)`. If `MaxReplays > 0 && replays >= MaxReplays`, park. Otherwise publish as today.
  ```sql
  SELECT count(*) FROM dlq_replay_log l
  WHERE l.dlq_topic = $1 AND l.event_id = $2 AND l.outcome = 'replayed'
    AND l.resolved_at >= coalesce((SELECT max(p.unparked_at) FROM dlq_replay_parked p
                                   WHERE p.dlq_topic = $1 AND p.event_id = $2), '-infinity')
  ```
  Original failure plus 3 failed replays gives 4 copies; copies 1–3 are replayed and copy 4 is parked. Any `error_type` counts, and
  the parked row records the latest one.
- **Invariant:** between two unparks, at most `N` `replayed` rows exist per `(dlq_topic, event_id)`. This holds even when a
  consumer crash wrote two DLQ copies of one failure, because every publish adds a row before the next count is taken.
- **Why a per-record query.** The lock (Q4 of OPS-H7) serialises every writer (replay and unpark), so count-then-publish has no
  race. Each committed `MarkResolved` is visible to the next count, including rows written earlier in the same run. The new index
  makes the query an index lookup.
- **Dry run.** Nothing is written, so a dry run adds an in-memory `tally[event_id]` of its own would-be publishes to the count. Its
  `would park` lines then match what a real run would do. This only matters when two unresolved copies of one ID are in range.

### Q3. Schema: migration `000006_dlq_replay_parked` (agree)
`000005_crawl_watermarks` is the latest migration, so the next free number is `000006`.
```sql
-- up
CREATE TABLE IF NOT EXISTS dlq_replay_parked (
    dlq_topic    TEXT NOT NULL,
    partition    INT NOT NULL,
    dlq_offset   BIGINT NOT NULL,
    event_id     TEXT NOT NULL,
    target_topic TEXT NOT NULL,
    paper_id     TEXT,
    error_type   TEXT,
    replays      INT NOT NULL,              -- the Q2 count when it was parked
    parked_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    unparked_at  TIMESTAMPTZ,               -- NULL = still parked
    PRIMARY KEY (dlq_topic, partition, dlq_offset));
CREATE INDEX IF NOT EXISTS dlq_replay_parked_event_idx ON dlq_replay_parked (dlq_topic, event_id);
CREATE INDEX IF NOT EXISTS dlq_replay_log_event_idx    ON dlq_replay_log (dlq_topic, event_id);
-- down: only what 000006 added
DROP INDEX IF EXISTS dlq_replay_log_event_idx;
DROP TABLE IF EXISTS dlq_replay_parked;
```
- `dlq_replay_log` and its `outcome` CHECK are not changed. Adding an index to an existing table is allowed without an ADR (AGENTS.md §2).
- Everything uses `IF NOT EXISTS`, because `migrate` re-applies every file.
- The header comment states the reset rule. The README "Reset a DLQ" line gains `DELETE FROM dlq_replay_parked WHERE dlq_topic = $1;`.

### Q4. Checkpoint: a parked offset is resolved (agree)
- **Write path.** `Resolution` gains `OutcomeParked = "parked"` and the fields `PaperID`, `ErrorType` and `Replays`. In
  `PGStore.MarkResolved`, the parked outcome inserts into `dlq_replay_parked` instead of `dlq_replay_log`
  (`ON CONFLICT DO NOTHING`). It runs in the **same** `pgx.BeginFunc` transaction as the checkpoint `GREATEST` upsert
  (`store.go:95-117`).
- **Why reuse `MarkResolved`.** The manager reuses its existing `mark` closure (`manager.go:298-311`) as it is: `contiguous`,
  `WithoutCancel` and the error text. A parked record therefore moves the checkpoint exactly like a replayed one, and no second
  write path exists that could be split from the checkpoint (mutant M6).
- **Read path.** `PGStore.Resolved` becomes `SELECT dlq_offset FROM dlq_replay_log WHERE … UNION SELECT dlq_offset FROM
  dlq_replay_parked WHERE …`. A parked offset stays resolved after an unpark; unpark publishes it by itself (Q7).

### Q5. Filters, limit, dry run (agree)
In the per-record closure (`manager.go:313-352`), parking is decided **after** the envelope rule and the `--error-type` check, and
**before** `Publish`:
- An unreplayable record is never parked: it has no event_id.
- A record the filter skips is never parked and still sets `contiguous = false` (OPS-H7 Q6 unchanged).
- A parked record does not increment `res.Published`, so `--limit` still counts published records only.
- In a dry run, `mark` already writes nothing (`:302`). The line says `would park`, and the summary counts it.

### Q6. `arxivlens dlq parked [--topic T]` (agree)
- **Reads Postgres only.** No lock, no Kafka read (the fake reader asserts zero reads). It takes the store from the same `deps` the
  `replay` command uses.
- **Store method:** `Parked(ctx, topic, eventID string)`, where `eventID = ""` means every event. It returns the copies with
  `unparked_at IS NULL`, newest first (`ORDER BY parked_at DESC, partition DESC, dlq_offset DESC`). `parked` keeps the first row per
  event_id.
- **Output:** one line per event, `P/O  event_id  paper_id  error_type  replays=N  parked_at(RFC 3339)`, then `N parked`. An empty
  topic prints `No parked records in <T>` and exits 0.

### Q7. `arxivlens dlq unpark --topic T --event-id X [--dry-run]` (agree, with two clarifications)
`Manager.Unpark(ctx, topic, eventID, dryRun)`:
1. **Lock.** Unless it is a dry run, take `TryLock(topic)`, the **same** advisory lock key as replay, so an unpark can't run while a
   replay is counting. If the lock is held, it returns the existing `lockedError` (same message, `errors.Is(err, ErrLocked)`), exits 1
   and publishes nothing. A dry run takes no lock, as in OPS-H7 Q7.
2. **Look up the newest copy.** `rows := store.Parked(topic, X)`. With no rows, the error is `no parked record for event_id X in T`
   (exit 1). That covers an unknown ID and a second unpark of the same ID.
3. **Read that copy from Kafka.** `newest := rows[0]`, read with `Reader.Read(topic, p, o, o+1)` after a `Watermarks` check.
   - If `o < Low`, it fails with `parked copy P/O of X expired from T (retention); re-ingest the paper instead`.
   - The envelope comes from `replayEnvelope` with the same `source`, so the event_id is the same. If it isn't X, it is an error and
     nothing is published. That guards against identity drift.
4. **Publish, then write.** `Publish` (skipped in a dry run). Then, in one transaction (`store.Unpark`, `WithoutCancel`):
   - `UPDATE dlq_replay_parked SET unparked_at = now() WHERE dlq_topic=$1 AND event_id=$2 AND unparked_at IS NULL`. If 0 rows change,
     it fails.
   - `INSERT INTO dlq_replay_log (…, outcome) VALUES (…, newest P/O, 'replayed') ON CONFLICT DO NOTHING`.
5. **Print** `P/O  UNPARKED X -> target`. A dry run prints `P/O  would unpark X -> target` under the `DRY RUN` header.

- **Clarification 1: what "N fresh tries" counts.** Both statements use `now()`, which Postgres fixes for the whole transaction. So
  the unpark's own log row has `resolved_at = unparked_at`, and the Q2 `>=` **counts it as try 1 of N**. After an unpark the event is
  published at most N times in total (the unpark plus N−1 replays) before it parks again, which is the same budget as the first
  epoch. If pm-lead wants the unpark plus N replays, the change is `>=` → `>` in one place (open question 1).
- **Clarification 2: the payload is not stored in Postgres.** Unpark re-reads the DLQ record, so Kafka stays the only copy of the
  payload and the envelope rule stays in one function. The cost is that a copy deleted by retention can't be unparked; the error says
  so (alternative 3).
- **Crash after the ack, before the commit.** The event stays parked, and running `unpark` again publishes the same event_id once
  more. The processor's L2 ledger absorbs the duplicate.

### Q8. `dlq replay` output (agree)
- **Parked line:** `P/O  PARKED  X  (replayed N times; unpark: arxivlens dlq unpark --topic T --event-id X)`. In a dry run:
  `P/O  would park  X  (replayed N times; unpark: …)`.
- **Summary:** `replay summary: published=P unreplayable=U parked=K dry_run=B`. `parked=` comes **after** `unreplayable=`, so
  `stack.yml:405`'s `sed 's/^replay summary: published=\([0-9]*\) .*/\1/p'` still parses it.
- **Shell quoting.** `T` and `X` are printed bare when they match `^[A-Za-z0-9._:/-]+$`, which covers every ULID and topic. Anything
  else is single-quoted (`'` becomes `'\''`). The round-trip test pastes both forms.

### Q9. Risk: a healthy record parked by an outage (agree)
- **Accepted risk.** A downstream outage that lasts through N consecutive replays parks a healthy event: each of those failures has
  already used 3 in-process retries.
- **How it shows up.** The summary prints `parked=K`, each parked line prints a pasteable unpark command, and `dlq parked` lists them.
  Recovery is one command per event.
- **Turning it off.** `--max-replays 0` disables parking for a run. The README says so.
- **Second, smaller risk.** A consumer crash between its DLQ write and its commit can write two copies of one failure. Each copy uses
  one replay, so that event parks after fewer cycles. The invariant above still holds, and unpark recovers it.

### Files and size (changed lines, incl. tests; fakes and deletions estimated separately, lesson OPS-H8)
| File | Lines |
|---|---|
| `migrations/000006_dlq_replay_parked.{up,down}.sql` (new) | 25 |
| `internal/dlq/store.go`: `Resolved` union, parked branch in `MarkResolved`, `ReplayCount`, `Parked`, `Unpark` | 85 |
| `internal/dlq/manager.go`: options/result fields, `Store` methods, park decision + dry-run tally (~25), `Unpark` (~45) | 100 |
| `cmd/arxivlens/main.go`: `--max-replays`, PARKED line + quoting, `parked` and `unpark` commands | 85 |
| `internal/dlq/manager_test.go`: `fakeStore` extension (~45), park/checkpoint/dry-run/unpark tables (~170) | 215 |
| `internal/dlq/store_integration_test.go`: cleanup of the new table, 3 tests | 95 |
| `cmd/arxivlens/dlq_test.go`: `cliStore` extension (~30), parked/unpark/round-trip (~60) | 90 |
| `tests/test_m4_chaos.py`: AC7 test | 65 |
| `.github/workflows/db.yml`: snapshot greps + 000006 down → up step | 12 |
| `README.md` "DLQ replay" | 18 |
| **Total** (≈ 300 code, ≈ 465 tests; about 5 deleted) | **≈ 790** |

That is above the ticket's ~600 and at the 800 guideline. The difference is mostly the two fakes (`fakeStore`, `cliStore`), which
must grow because `Store` grows. There is no seam that splits this cleanly: unpark is what makes the printed `unpark:` command and
AC6 work. If the build goes past about 850, I will report it at PR time rather than cut tests (open question 2).

## Alternatives considered
1. **A `parked` value in `dlq_replay_log.outcome`.** One table, and `Resolved` needs no union. Rejected: it changes an existing CHECK
   constraint, which needs an ADR (AGENTS.md §2, ticket Q3).
2. **A failure counter on `DLQPayload`, or reading `Attempts` across copies.** Rejected: `DLQPayload` and `events.{go,py}` are
   contracts, and both writers reset per-record state. The replay log already has what the count needs.
3. **Store the replay envelope (JSONB) in `dlq_replay_parked`**, so unpark doesn't depend on Kafka retention. Rejected for now: it
   keeps a second copy of the payload, and a parked event the operator ignores past retention can be re-ingested. It is a small change
   later (an added nullable column) if retention turns out to be too short in practice.
4. **Load all counts per run** (`GROUP BY event_id` once, then count in memory). It needs fewer queries, but it scans the topic's
   whole log history on every run, and the real path would have two sources of truth. Rejected in favour of the indexed per-record
   query. Only dry run keeps a tally.
5. **A clock-free epoch:** store a baseline count at unpark and subtract it, instead of comparing timestamps. That is more robust to
   a wall clock stepping back on the Postgres host, but it adds a column and a subtraction for a rare edge. Rejected. Both timestamps
   come from the same server's `now()`.
6. **Automatic unpark after a time-to-live.** Out of scope (ticket), and it would bring the loop back.

## Contracts and invariants
- **Shared contracts:** the schema change is additive only, one table and two indexes (no ADR, AGENTS.md §2). No change to the
  envelope, `DLQPayload`, `events.go`/`events.py`, the HTTP API or the embedding model. `git diff origin/main -- shared/
  migrations/00000[1-5]*` stays empty (AC9).
- **Commit-after-process:** a replayed record is still marked only after the broker acks. A parked record publishes nothing, so its
  mark has no ack to wait for. Unpark marks only after its own ack.
- **One transaction per record:** the parked row and the checkpoint move together (M6). For unpark, `unparked_at` and the log row
  are written together.
- **Lock:** every write path (replay, unpark) holds the per-topic advisory lock. The count-then-act step can't interleave. `parked` and
  dry runs only read.
- **Idempotency:** a re-published event keeps its event_id (OPS-H7 Q5). The parked insert and the unpark log insert are
  `ON CONFLICT DO NOTHING`. `GREATEST` never moves a checkpoint back.
- **traceparent:** replay and unpark both use `replayEnvelope`, which copies the DLQ record's `traceparent`. Unchanged.
- **Retry 3× / DLQ diagnostics:** the consumers aren't touched.

## Test plan
| AC | Test (name / type) | CI job |
|---|---|---|
| AC1 | This doc; pm-lead decision below | — |
| AC2 | `TestReplayParking` (unit, fakes), rows: `3 prior rows parks` (no Publish, one parked row, checkpoint moves), `2 prior rows publishes`, `3 rows before last unpark publishes`, `MaxReplays 0 never parks`, `latest error_type recorded` | Go |
| AC3 | `TestReplayParkCheckpoint` rows: `parked mid-partition does not pin; next run publishes 0 for it`, `filter-skipped before parked still pins`, `limit 1 with parked first publishes 1`; `TestReplayParkAtomic` (fake fails the parked write → no parked row, checkpoint unmoved, exactly one `MarkResolved` carrying both the row and `Next`) | Go |
| AC4 | `TestReplayParkDryRun`: `would park` + `parked=1`, 0 Publish, 0 store writes, tally row (two unresolved copies of one ID → second is `would park` at N=1) | Go |
| AC5 | db.yml `Migrate run 1/2` (snapshot greps for `dlq_replay_parked.*` and both indexes) + new step `Migration 000006 down drops the parked table and index (then up again)`; `TestParkedStore_Integration` (`Resolved` returns parked offsets; `MarkResolved` parked + checkpoint; `Parked` newest-first, excludes unparked); `TestReplayCountUnpark_Integration` (count honours `unparked_at`, the unpark row counts as 1); `TestMarkParkedAtomic_Integration` (a test trigger raises on the checkpoint upsert for its topic → no parked row) | DB |
| AC6 | `TestDLQParkedCLI` (lists one line per event_id, `N parked`, `No parked records in T`, 0 Kafka reads); `TestDLQUnparkCLI` rows: `publishes newest copy once + log row`, `second unpark exits 1`, `unknown event_id exact message`, `lock held → exit 1, lock message, 0 publish`; `TestDLQParkRoundTrip` (run replay, extract the `unpark:` command as printed, incl. a quoted ID, execute it, assert that event unparked) | Go |
| AC7 | `tests/test_m4_chaos.py::test_replay_parks_poison_record`: publish a fresh corrupt `9999.00001` envelope (new event_id E) → poll ≤ 120 s for the processor's DLQ copy → `replay --max-replays 1` run 1 publishes E → poll ≤ 120 s for E's new copy → run 2 prints `PARKED  E` → run 3 publishes 0 for E → `dlq parked` lists E. `finally`: README reset for `papers.downloaded.dlq` (all three tables), so the later `B-PIPE: dlq replay` stack step still finds records to replay | Full stack |
| AC8 | QA mutants, local scratch checkout. M1 `>=`→`>`: `TestReplayParking/3 prior rows parks`. M2 no `unparked_at`: `TestReplayCountUnpark_Integration`. M3 `Resolved` without union: `TestParkedStore_Integration` (+ AC7 run 3). M4 park filter-skipped: `TestReplayParkCheckpoint/filter-skipped…`. M5 parked counts to limit: `…/limit 1 with parked first…`. M6 two writes: `TestReplayParkAtomic` + `TestMarkParkedAtomic_Integration`. M7 unpark without lock: `TestDLQUnparkCLI/lock held`. M8 oldest copy: `TestDLQUnparkCLI/publishes newest…` (two parked copies). M9 `0` parks: `TestReplayParking/MaxReplays 0…`. C1 additions (written back at PR time): M1b count SQL `>=`→`>`: `TestReplayCountUnpark_Integration` (the unpark row counts as 1). M6 integration half (parked INSERT outside the checkpoint tx): `TestMarkParkedAtomic_Integration`. M10 unpark writes before `Publish`: `TestDLQUnparkCLI/publish fails → still parked, no log row, exit 1`. M11 no identity guard: `TestDLQUnparkCLI/parked copy decodes to another event_id`. M12 no dry-run tally: `TestReplayParkDryRun/tally row`. M13 `ReplayCount` error read as 0: `TestReplayParkCountErrorStops`. QA r1 extras, rework 1: X2 unpark-epoch subquery without `p.event_id`: `TestReplayCountUnpark_Integration` (F's unpark in the same topic leaves E's count at 3). X3 subquery without `p.dlq_topic`: same test (E's unpark in `.other` leaves its count here at 3). X13 unpark commit without `WithoutCancel`: `TestUnparkExpiredAndCancel` (the fake `MarkUnparked` now fails on a cancelled ctx, like pgx) | local (QA) |
| AC9 | CI on the PR head; the `git diff` command in AC9 | all |
| Docs | README "DLQ replay": `--max-replays`, `dlq parked`, `dlq unpark`, when to unpark, reset line | review |

- **Failure paths covered:** a store error on `ReplayCount` stops the run with nothing published; an expired parked copy; a
  mismatched event_id on unpark; a negative `--max-replays`; a cancel after the publish ack (the unpark commit survives, via
  `WithoutCancel`).
- **Delivery-semantics code under mutation testing:** the threshold, the count SQL, the `Resolved` union, the parked transaction, and
  unpark's lock, order and transaction. That is M1–M9.
- **Guarding indexes.** Test assertions guard slice indexes, so a mutant fails an assertion instead of panicking the package
  (lesson OPS-H6).
- **Local runs.** Unit tests with Go 1.25.1 (`/usr/local/go1.25.1`). The Postgres tests run on a local PG16 if it is available;
  otherwise CI only, and the PR will say which.

## Risks and rollout
- **A healthy record gets parked:** see Q9. It is visible and fixed with one command.
- **Migration rollback:** `000006` down drops only its table and indexes. Code from before this PR ignores the table, but would then
  replay parked offsets again (back to today's loop). That is safe, just noisy.
- **First deploy:** existing log rows count toward N. A DLQ that has already looped N times parks on the first run after the deploy.
  That is intended, and `--dry-run` shows it first (README).
- **Sequencing:** the build branch starts only after B-ASK merges, or pm-lead confirms that no open PR touches `README.md` (ticket).

## Open questions for pm-lead
1. **The unpark budget (Q7, clarification 1).** Should the unpark's publish count as try 1 of N (`>=`, proposed), or should it be
   the unpark plus N replays (`>`)?
2. **Size.** The estimate is ≈ 790 against the ~600 in the ticket. Is one PR up to about 850 OK, with no test cuts? If a split is
   required, the only honest seam is the Small stack-proof follow-up (AC7 in its own PR), and I don't recommend it.
3. **The AC7 cleanup.** It resets all replay state for `papers.downloaded.dlq` at the end of the test, so that the later B-PIPE stack
   step keeps working. Is that acceptable, or should the B-PIPE step move before `make test-full` instead (a `stack.yml` reorder)?

None of these needs Mahesh; no ADR is needed.

## PM decision
**Approved with conditions** (pm-lead, 2026-11-29). Reviewed against `agents/tasks/B-DLQ2.md` (Q1–Q9, AC1–AC9), the
B-PIPE reviews (`agents/reviews/B-PIPE/report.md`: QA r1 finding 4 poison loop, PM B-PIPE-2 decision, finding 1
ledger-poisoning by a shared event_id) and app `main` `41956e9`.

I spot-checked these claims against the code, and they hold:
- Go DLQ writer: `consumer.go:168-176` stores the consumed bytes.
- Python DLQ writer: `kafka_client.py:100-117` stores the consumed bytes. Its `original_msg is None` branch has a
  test-only caller and gives `{}`, which replay resolves as `unreplayable`.
- `MarkResolved` is one `pgx.BeginFunc` (`store.go:95-117`), so the parked branch shares the checkpoint transaction.
- `stack.yml`'s `sed 's/^replay summary: published=\([0-9]*\) .*/\1/p'` still parses with `parked=` after
  `unreplayable=`.

Every ticket default is kept, so nothing changes in a contract (envelope, `DLQPayload`, HTTP), and the schema change is
additive (a table and two indexes), so no ADR is needed.

### Answers
1. **Unpark budget: `>=`, the unpark's own publish is try 1 of N.** This is approved as proposed. Every epoch gets the
   same budget: N publishes in total, then the next copy parks. An operator unparks after a fix, so one try usually
   settles it. The README "DLQ replay" text must say: "after `unpark`, the event gets N tries in total, counting the
   unpark's own publish". A test pins it: in `TestReplayCountUnpark_Integration`, the unpark row counts as 1, and with
   N = 1 the next copy parks straight away. Mutant M1b (below) is the `>=` → `>` swap in the count SQL.
2. **Size: one PR of up to about 850 lines is OK, with no test cuts.** The ticket's ~600 under-counted the two fakes,
   and unpark is what makes the printed `unpark:` command work, so I agree there is no reviewable seam. If the diff
   passes about 900, stop and report at PR time. Don't split it and don't trim tests. AC7 stays in this PR.
3. **AC7 cleanup: accepted, but snapshot and restore, not a blanket reset. Don't reorder `stack.yml`.**
   - Why not reorder: the B-PIPE step needs the corrupt-PDF records that `make test-full` (`test_m4_chaos.py`) leaves
     in `papers.downloaded.dlq` (`stack.yml` comment above "B-PIPE: dlq replay…"), so it can't move before it.
   - Why not a blanket reset: the same test also runs under a developer's local `make test-full`, where a reset would
     wipe that person's real replay state for the topic.
   - So at the start, the test copies the rows of `dlq_replay_checkpoints`, `dlq_replay_log` and `dlq_replay_parked`
     for `papers.downloaded.dlq`. In `finally`, it deletes that topic's rows and re-inserts the copy, so the B-PIPE
     step sees exactly the state it would have seen without AC7.
   - The test's docstring says that its `dlq replay` runs replay the **whole** topic (other tests' records too), and
     that its assertions are scoped to event E's lines.

### Conditions (part of the PR's review; QA checks each)
- **C1, more mutation targets.** The B-PIPE lesson was that delivery-order and identity mutants survived without
  named tests. M1–M9 are well mapped, but unpark's ordering and identity guard have none. Add these to the test plan's
  AC8 row (write back here at PR time) with a named test each:
  - **M1b** count SQL `>=` → `>`: `TestReplayCountUnpark_Integration` (the unpark row counts).
  - **M10** unpark writes `unparked_at` and the log row before `Publish`: a new row
    `TestDLQUnparkCLI/publish fails → still parked, no log row, exit 1`. A fake publisher errors, and `dlq parked`
    still lists X.
  - **M11** drop the unpark event_id identity guard: a row where the parked copy's envelope decodes to a different ID.
    It must give an error, with 0 publishes.
  - **M12** drop the dry-run tally: `TestReplayParkDryRun` tally row (already planned; name it).
  - **M13** a `ReplayCount` store error treated as count 0: a failure-path row where the run stops with 0 publishes
    and the error text names the store.
- **C2, SQL mutants need Postgres.** M1b, M2, M3 and M6 (integration half) live in SQL, so only the `-tags
  integration` tests can kill them. QA runs them against a local Postgres 16. If none is available, QA lists them as
  "not run: no Postgres" and I decide at final review. Mutants are never pushed: `db.yml` runs only on PRs and `main`.
  M3 is also covered end to end by AC7 run 3.
- **C3, time budget.** AC7 adds up to 2 × 120 s of polling to `AC4: make test-full` (`timeout-minutes: 20`). Quote the
  test's duration (`-rA` / `--durations`) and the step's total against 20 min in the PR, as for EVAL-3.
- **C4, README text.** The README "DLQ replay" section must cover:
  - `--max-replays N` (default 3, `0` = off);
  - the first-deploy effect (existing log rows count, so run `--dry-run` first);
  - the unpark budget (answer 1);
  - an unpark of a copy past retention fails, and the fix is to re-ingest;
  - the "Reset a DLQ" line including `dlq_replay_parked`.
- **C5, sequencing (ticket).** The build branch starts after B-ASK merges, because both edit `README.md`.

Ticket ACs amended in the same decision (lesson FE-3a): AC7 (snapshot/restore), AC8 (M1b, M10–M13; the SQL-mutant
rule) and the size estimate.

