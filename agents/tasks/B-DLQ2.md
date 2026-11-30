# B-DLQ2: DLQ replay parks records that keep failing, instead of re-sending them on every replay

| | |
|---|---|
| **Owner** | backend-engineer |
| **Priority** | P1 (operability; OPS-2 follow-on, new scope agreed by Mahesh 2026-11-29) |
| **PRD ref** | Product PRD OPS-2 (list/inspect/replay), §5.3 risks ("DLQ for parse failures, replay after fixes"); Technical PRD §5 (DLQ manager), §8.2; design `docs/design/OPS-H7.md` Q5/Q6 |
| **Depends on** | B-PIPE (Done, #133/#134). No ADR: the schema change is one new table and one new index only (AGENTS.md §2). **Shared file:** `README.md` (the "DLQ replay" section, lines 188–230 at `41956e9`); B-ASK edits line 167. The design can start now. The build branch starts once B-ASK is merged, or pm-lead confirms at pick time that no open PR touches `README.md` |
| **Jira** | `KAN-n` (one story; `labels = "task-B-DLQ2"`) |
| **Tier** | Large. Design first: a new `docs/design/B-DLQ2.md` (template, about 1–2 pages), which pm-lead approves before code. Don't append to the 400-line `OPS-H7.md`; link it instead |
| **Size estimate** | ~790 changed lines incl. tests (design table: ≈300 code, ≈465 tests). One PR up to ~850 is approved with no test cuts; past ~900, stop and report (PM decision, answer 2) |
| **Absorbs** | The "DLQ known-poison" decision (B-PIPE-2 PM review, `agents/reviews/B-PIPE/report.md` › Decisions for Mahesh; B-PIPE-1 QA finding 4) |
| **Branch** | `agent/backend/B-DLQ2` from `origin/main` |
| **Status** | In QA: PR #138 (draft), round 2 at `2aac976`. QA r1 FAIL (`2554d83`, mutants X2/X13 survived) → reworked |

## Goal
A permanently corrupt input (stack: `9999.00001`, corrupt PDF) comes back to the DLQ at a new offset every time it is
replayed. Each `dlq replay` sends it once more, and it fails again, forever (OPS-H7 design Q5, as built). Today the
operator stops the loop by hand with `--error-type` or by fixing the input. After this bundle, replay recognises a
record that has already been replayed N times and come back, **parks** it (resolved, not published), and says so.
The operator can list parked records and unpark one after fixing its cause.

## Design questions (answer each in `docs/design/B-DLQ2.md`; pm-lead's recommended defaults)
| # | Question | Recommended default |
|---|---|---|
| Q1 | **Identity.** What makes two DLQ records "the same failing event"? | The replay `event_id`: a full envelope keeps its own, and a raw payload gets the deterministic ULID (OPS-H7 Q5). Raw payloads are stable from their second cycle on, because the consumer's DLQ copy of a replayed record is the full envelope it received. **Verify this for both DLQ writers** (Go `internal/kafka` retry/DLQ and Python `services/common`): cite the line that writes `OriginalValue` as the consumed bytes. If one doesn't, say so; that is a stop-and-report |
| Q2 | **Threshold.** When is a record parked? | `--max-replays N` (default **3**; `0` = never park). Before publishing, count the `dlq_replay_log` rows with `outcome = 'replayed'` for `(dlq_topic, event_id)` with `resolved_at` after the event's last unpark. If the count is ≥ N, park instead of publishing. The original failure plus 3 replay failures make 4 DLQ copies, and the 4th is parked. Any `error_type` counts; record the latest one |
| Q3 | **Where parked records live.** | New migration `000006_dlq_replay_parked.{up,down}.sql`: table `dlq_replay_parked(dlq_topic, partition, dlq_offset, event_id, target_topic, paper_id, error_type, replays, parked_at, unparked_at)`, PK `(dlq_topic, partition, dlq_offset)`, index `(dlq_topic, event_id)`; plus index `dlq_replay_log(dlq_topic, event_id)` for the Q2 count. No change to the existing tables: the `outcome` CHECK stays, and changing it would need an ADR. `IF NOT EXISTS` (migrate re-applies every file). The down migration drops only what 000006 added |
| Q4 | **Checkpoint.** How does a parked offset advance the checkpoint? | A parked offset counts as resolved. `Store.Resolved` returns the union of the log and parked offsets, and parking writes the parked row and moves the checkpoint in **one transaction**, as `MarkResolved` does |
| Q5 | **Filters, limit, dry run.** | Parking is decided only for records that pass `--error-type`; a filtered-out record still pins the checkpoint (Q6 unchanged). Parked records don't count toward `--limit`, which counts published records. `--dry-run` prints `would park` with the count and writes nothing |
| Q6 | **Operator: list.** | `arxivlens dlq parked [--topic T]` lists one line per parked `event_id` (latest parked copy): `P/O  event_id  paper_id  error_type  replays=N  parked_at`, then `N parked`. On an empty topic it prints `No parked records in <T>`. No lock is needed (plain SELECTs) |
| Q7 | **Operator: unpark.** | `arxivlens dlq unpark --topic T --event-id X [--dry-run]`. It takes the replay lock, sets `unparked_at` on X's parked rows, publishes X's **newest** parked copy once (after the ack, a `replayed` log row for that offset, in one transaction with the `unparked_at` update), and prints `P/O  UNPARKED event_id → target`. The Q2 count restarts from `unparked_at`, so X gets N fresh tries. An unknown event_id exits 1 with `no parked record for event_id X in T` |
| Q8 | **Output of `dlq replay`.** | Each parked record prints `P/O  PARKED  event_id  (replayed N times; unpark: arxivlens dlq unpark --topic T --event-id X)`, and the summary gains `parked=N`. The printed unpark command must work when pasted (round-trip test, AC6) |
| Q9 | **Risk.** | A transient outage during N consecutive replays can park a healthy record. That is acceptable: unpark is one command, and the summary shows the parked count. Say whether an operator can set `--max-replays 0` to turn parking off (yes) |

If the design wants something other than these defaults, it says why. pm-lead decides at design review. An open
question that only Mahesh can answer means the task becomes `Blocked (needs decision)`; don't guess.

## Scope
- Files: `migrations/000006_dlq_replay_parked.{up,down}.sql` (new); `internal/dlq/manager.go`, `store.go`,
  `manager_test.go`, `store_integration_test.go`; `cmd/arxivlens/main.go`, `dlq_test.go`; `tests/test_m4_chaos.py`
  (stack proof); `.github/workflows/db.yml` (a down → up check for 000006 beside the existing 000004 one, `db.yml:90-94`); `README.md` "DLQ replay" section (the commands at lines 188–190, the bullet list at 217–233, and the
  "Reset a DLQ" line, which must also clear `dlq_replay_parked`).
- Out of scope: the envelope, `DLQPayload` and `events.py`/`events.go` (contracts; nothing changes there); the retry
  policy of the consumers; automatic unpark; Prometheus/OPS-6 metrics; `dlq list`/`inspect` output.

## Acceptance criteria
- [ ] AC1 Design. `docs/design/B-DLQ2.md` answers Q1–Q9, has a test plan that maps each AC to a test name, and
      gives a size table. pm-lead's PM decision is Approved before the first code commit.
- [ ] AC2 Parking, unit (fakes):
      - With `MaxReplays = 3`, an event_id with 3 prior `replayed` rows is parked: no `Publish` call, one parked row,
        and the checkpoint moves past it.
      - With 2 prior rows it is published.
      - With 3 prior rows, all before its last `unparked_at`, it is published.
      - `MaxReplays = 0` never parks.
      Each case is a named table row.
- [ ] AC3 Checkpoint and resume:
      - A parked offset in the middle of a partition doesn't pin the checkpoint. The next run starts after it and
        publishes 0 for that event.
      - A record skipped by `--error-type` before a parked one still pins the checkpoint (OPS-H7 Q6 unchanged).
      - `--limit 1` with a parked record first still publishes 1 record.
      - The parked row and the checkpoint move are written in one transaction: a store fake that fails the write
        leaves no parked row and an unmoved checkpoint.
- [ ] AC4 Dry run: prints `would park` with the count, makes no `Publish`, and writes no parked row and no
      checkpoint (fake store asserts zero writes).
- [ ] AC5 Postgres (`store_integration_test.go`, the `db.yml` job `DB (migrate twice, HNSW plan + recall)`):
      - migrate twice is clean;
      - the down migration then the up migration again is clean;
      - the Q2 count query honours `unparked_at`;
      - `Resolved` returns parked offsets.
      Quote the test names from the job log.
- [ ] AC6 CLI:
      - `dlq parked` lists, and prints the empty-topic message.
      - `dlq unpark` publishes X's newest parked copy once and writes its log row. A second `unpark` of the same
        event_id exits 1 (no parked row left that isn't unparked).
      - An unknown event_id exits 1 with the exact message.
      - Unpark takes the lock: while a fake holder holds it, unpark exits 1 with the lock message and publishes nothing.
      - **Round-trip**: run the `unpark:` command printed by `dlq replay`, as printed, and assert that it unparks that
        event (lesson OPS-H7a2b).
- [ ] AC7 Stack proof, `tests/test_m4_chaos.py`. Run it in `Full stack (compose + make test-full)`. Using the corrupt
      paper `9999.00001` and `--max-replays 1`:
      - replay run 1 publishes it;
      - wait (poll, bounded, e.g. 120 s) until the processor's new DLQ record appears;
      - replay run 2 prints `PARKED` for that event_id;
      - replay run 3 publishes 0 records for it;
      - `dlq parked` lists it.
      Quote the test's PASSED line from the job log. If the runner prints only dots, quote the summary line and the
      test's own print.
      Cleanup (PM decision, answer 3): snapshot this topic's rows of all three replay tables at the start and
      restore them exactly in `finally`. Don't do a blanket reset and don't reorder `stack.yml`. Quote the test's
      duration and the `AC4: make test-full` step total against its 20 min.
- [ ] AC8 Mutation. DLQ replay checkpoints are risky code (AGENTS.md §2). QA runs these locally and never pushes
      them. Each must fail a named test:
      - M1: `>=` → `>` in the threshold;
      - M2: ignore `unparked_at` in the count;
      - M3: `Resolved` without parked offsets;
      - M4: park a filter-skipped record;
      - M5: count parked records toward `--limit`;
      - M6: park outside the checkpoint transaction (two writes);
      - M7: unpark without the lock;
      - M8: unpark publishes the oldest instead of the newest copy;
      - M9: `MaxReplays = 0` parks.
      - M1b: the count SQL `>=` → `>` (the unpark's own publish is try 1 of N);
      - M10: unpark writes before `Publish`;
      - M11: drop unpark's event_id identity guard;
      - M12: drop the dry-run tally;
      - M13: a `ReplayCount` error treated as 0.
      The SQL mutants (M1b, M2, M3, M6 integration half) run against a local Postgres 16. Without one, QA writes
      "not run: no Postgres" and pm-lead decides at final review.
- [ ] AC9 CI green on the PR head: `Go (vet, gofmt, test, build)`, `DB (migrate twice, HNSW plan + recall)`,
      `Full stack (compose + make test-full)` and `Agent ownership check`. `git diff origin/main --
      shared/ migrations/00000[1-5]*` is empty.
- [ ] Docs:
      - README "DLQ replay": `--max-replays`, `dlq parked`, `dlq unpark`, what parking means and when to unpark,
        and the "Reset a DLQ" line extended to `dlq_replay_parked`.
      - pm-lead updates the Product PRD OPS-2 note after merge.

## Checklist
- [ ] (none yet)

## Verification
```bash
cd app
make test-unit && make lint
go test ./internal/dlq/ ./cmd/arxivlens/ -run 'Replay|Park|Unpark' -v
git diff origin/main -- shared/ 'migrations/000001*' 'migrations/000002*' 'migrations/000003*' 'migrations/000004*' 'migrations/000005*'   # empty
# CI: db.yml (store integration), stack.yml (AC7). QA: mutants M1-M9 in a local scratch checkout.
```

## Notes
- 2026-11-29 (pm-lead): Specced from Mahesh's chat decision (2026-11-29, 16:30 IST): "DLQ known-poison parking: replay
  parks records that keep failing, instead of re-DLQing them on every replay". Background:
  - the B-PIPE-2 PM review (`agents/reviews/B-PIPE/report.md` › Decisions for Mahesh);
  - B-PIPE-1 QA finding 4: the stack shows `9999.00001` going 6/0 → 6/1 → 6/2;
  - `docs/design/OPS-H7.md` Q5.
  Checked on `41956e9`:
  - `dlq_replay_log` already stores `event_id` (`migrations/000004_dlq_replay.up.sql`), so the Q2 count needs no new
    data, only an index;
  - its `outcome` CHECK allows only `replayed`/`unreplayable`, so parked records get their own table (Q3) rather than
    an ALTER, which would need an ADR;
  - the latest migration is `000005_crawl_watermarks`.
- 2026-11-29 (pm-lead): Design approved with conditions C1–C5 (`docs/design/B-DLQ2.md` › PM decision). Answers to the design's open questions:
  1. `>=`: the unpark is try 1 of N, and the README says so.
  2. One PR of up to ~850 lines, no test cuts; past ~900, report.
  3. AC7 restores a snapshot of the replay state rather than resetting it, and `stack.yml` keeps its order.
  AC7 and AC8 are amended above. Build starts after B-ASK merges.
- 2026-11-29 (backend-engineer): Design written, `docs/design/B-DLQ2.md` (read on `41956e9`). Q1 verified for both DLQ writers (Go `consumer.go:168-176`, Python `kafka_client.py:102-106`): consumed bytes, no stop. Agrees with the Q2–Q9 defaults, with clarifications: a dry-run tally; the unpark publish counts as try 1 of N; unpark re-reads the copy from Kafka. Size ≈ 790 (above ~600: the fakes grow with `Store`). 3 open questions for pm-lead. Status: Design, awaiting PM approval; no code.
- 2026-11-30 (orchestrator): Built on `agent/backend/B-DLQ2` from `c842611` (B-ASK merged); draft PR #138 at `2554d83`, 1109 changed lines. **Mahesh approved one PR at this size (2026-11-30, live: "One PR, 1109 lines")**, so no split and no test cuts. Developer local checks: Go 1.25.1 via pinned module clones, `go test ./...` and `-tags integration` on local PG16 pass; all 15 AC8 mutants killed. QA r1 FAIL: X2 (unpark epoch not per-event) and X13 (unpark commit cancel) survived; nits 3, 4, 7 fixed in rework r1 (`2aac976`, +47/−23, total 1165 lines); C1 AC8 row written back to the design. Nit 6 (C3 numbers in the PR body: step 59 s vs 20 min, suite 57.76 s, polls 0.6 s + 1.2 s) goes into the PR description at PM time.
