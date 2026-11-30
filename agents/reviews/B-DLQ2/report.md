<!-- Provenance: saved verbatim by the orchestrator from ArxivLens PR #138 comment 7283063201 (https://github.com/MaheshPulivarthi18/ArxivLens/pull/138#issuecomment-7283063201); the QA harness could not write this file. -->

[qa-reviewer] QA report — B-DLQ2 · PR #138 · round 1 · tier Large

**Verdict:** FAIL
**Reviewed commit:** `2554d83d0109c077a3426126fb8b7b76bf507415` · **Date:** 2026-11-30
**Ticket:** `agents/tasks/B-DLQ2.md` · **Design:** `docs/design/B-DLQ2.md` (approved with conditions C1–C5) · **PRD:** Product OPS-2, §5.3; Technical §5, §8.2

One-line reason: every AC is met and CI is green, and all 15 AC8 mutants are killed by their named tests. Two extra mutants on the replay-count identity and the unpark commit survive every test, and real PG16 probes show both change behaviour (findings 1–2).

(The QA harness refused to write `agents/reviews/B-DLQ2/report.md`. This comment is the full report; the orchestrator saves it there verbatim. The evidence is committed at `ba7fca8`.)

Evidence folder: https://github.com/MaheshPulivarthi18/arxivlens-agents/tree/ba7fca8c0502622feab2ae0f3cc90c401c5adc73/agents/reviews/B-DLQ2/evidence

## Test results
| Check | Source | Result |
|---|---|---|
| Go (vet, gofmt, test, build) | CI job 141950165999 | pass ([00](`` https://github.com/MaheshPulivarthi18/arxivlens-agents/blob/ba7fca8c0502622feab2ae0f3cc90c401c5adc73/agents/reviews/B-DLQ2/evidence/00-ci-checks.png?raw=true)) `` |
| DB (migrate twice, HNSW plan + recall) | CI job 141950165374 | pass, 7/7 `_Integration` tests PASS, 0 SKIP ([02](``` https://github.com/MaheshPulivarthi18/arxivlens-agents/blob/ba7fca8c0502622feab2ae0f3cc90c401c5adc73/agents/reviews/B-DLQ2/evidence/02-AC5-db-ci.png?raw=true)) ``` |
| Full stack (compose + make test-full) | CI job 141950165318 | pass, `522 passed, 2 skipped, 3 deselected in 57.76s` ([04](```` https://github.com/MaheshPulivarthi18/arxivlens-agents/blob/ba7fca8c0502622feab2ae0f3cc90c401c5adc73/agents/reviews/B-DLQ2/evidence/04-AC7-C3-stack-ci.png?raw=true)) ```` |
| Agent ownership check, Python M0 unit tests, Frontend, Pinned digests | CI | pass |
| Checks ran on | CI log | `HEAD is now at ded0203 Merge 2554d83… into c842611…` (current `main`, B-ASK #136 merged) |
| `go vet ./...`, `gofmt -l`, `go test ./...` | local, Go 1.25.1, scratch copy of the head (only `go.mod` differs: `replace` lines to pinned GitHub clones) | pass ([01](````` https://github.com/MaheshPulivarthi18/arxivlens-agents/blob/ba7fca8c0502622feab2ae0f3cc90c401c5adc73/agents/reviews/B-DLQ2/evidence/01-AC2-AC6-unit.png?raw=true)) ````` |
| `go test -tags integration -race ./internal/dlq/` | local PostgreSQL 16.15 | 5 PASS, 2 SKIP (Kafka-only; CI ran them) ([03](`````` https://github.com/MaheshPulivarthi18/arxivlens-agents/blob/ba7fca8c0502622feab2ae0f3cc90c401c5adc73/agents/reviews/B-DLQ2/evidence/03-AC5-pg16-local.png?raw=true)) `````` |
| `make test-unit && make lint` as make targets | not run locally: only the Go halves were run (above); the Python/frontend halves were not attempted in this sandbox. CI is the source of truth | — |
| `make eval` | not applicable: no retrieval/answering change | — |

## Acceptance criteria
| AC | Met? | Evidence |
|---|---|---|
| AC1 Design | ✅ | `docs/design/B-DLQ2.md` answers Q1–Q9, has a test plan and a size table. PM decision "Approved with conditions" 2026-11-29; first code commit `6f0d0f4` on 2026-11-30 ([09](``````` https://github.com/MaheshPulivarthi18/arxivlens-agents/blob/ba7fca8c0502622feab2ae0f3cc90c401c5adc73/agents/reviews/B-DLQ2/evidence/09-AC9-scope.png?raw=true)) ``````` |
| AC2 Parking, unit | ✅ | `TestReplayParking` rows `3_prior_rows_parks`, `2_prior_rows_publishes`, `3_rows_before_last_unpark_publishes`, `MaxReplays_0_never_parks`, `latest_error_type_recorded` (01). M1, M9 killed ([05](```````` https://github.com/MaheshPulivarthi18/arxivlens-agents/blob/ba7fca8c0502622feab2ae0f3cc90c401c5adc73/agents/reviews/B-DLQ2/evidence/05-AC8-mutants.png?raw=true)) ```````` |
| AC3 Checkpoint and resume | ✅ | `TestReplayParkCheckpoint` (3 named rows) + `TestReplayParkAtomic` (01). M4, M5, M6 killed (05) |
| AC4 Dry run | ✅ | `TestReplayParkDryRun` (`would park`, 0 marks/parked rows/checkpoints/locks) + `tally_row` (01). M12 killed (05) |
| AC5 Postgres | ✅ | db.yml job log: migrate run 1 and run 2 identical (107 objects); `000006 objects after down: 0; dlq_replay_log still there: 1`; `000006 objects after up again: 3`; `--- PASS: TestParkedStore_Integration (0.03s)`, `--- PASS: TestReplayCountUnpark_Integration (0.07s)`, `--- PASS: TestMarkParkedAtomic_Integration (0.02s)` (+4 existing); test rows left 0 (02). Reproduced on local PG16: up ×2, down, up; `outcome` CHECK unchanged (03) |
| AC6 CLI | ✅ | `TestDLQParkedCLI`; `TestDLQUnparkCLI` (7 rows: second unpark, unknown ID exact message, lock held, publish fails, other event_id, dry run, newest copy); `TestDLQParkRoundTrip` (bare and quoted IDs) (01). The PR's `shellQuote`, run through a real bash on 17 hostile inputs, round-trips every one ([07](````````` https://github.com/MaheshPulivarthi18/arxivlens-agents/blob/ba7fca8c0502622feab2ae0f3cc90c401c5adc73/agents/reviews/B-DLQ2/evidence/07-AC6-shellquote-bash.png?raw=true)). ````````` M7, M8, M10, M11, X14 killed (05) |
| AC7 Stack proof | ✅ | `PASSED tests/test_m4_chaos.py::test_replay_parks_poison_record`. Its own output: run 1 `6/1  replayed -> papers.downloaded  event_id=01M8PGSYGHNVJ38G9FESNBPA79`; the new copy `6/3` appeared after 1.2 s; run 2 `6/3  PARKED  01M8PGSYGHNVJ38G9FESNBPA79  (replayed 1 times; unpark: arxivlens dlq unpark --topic papers.downloaded.dlq --event-id 01M8PGSYGHNVJ38G9FESNBPA79)`; run 3 `replay summary: published=0 unreplayable=0 parked=0`; `dlq parked` lists `6/3  01M8PGSY…  9999.00001  FileDataError  replays=1`. The next step proves the snapshot/restore: B-PIPE starts at checkpoints `6=0` and gets `published=1` on each run (04) |
| AC8 Mutation | ✅ (AC list) / ❌ (extras) | M1–M13, M1b and M6i (the integration half of M6): all 15 killed by the named test, run both as the full suite and as `-run <named>`. The 4 SQL mutants are killed only with PG16 (05). QA extras X1–X15: X2, X3 and X13 survive everything; see findings 1–3 ([06](`````````` https://github.com/MaheshPulivarthi18/arxivlens-agents/blob/ba7fca8c0502622feab2ae0f3cc90c401c5adc73/agents/reviews/B-DLQ2/evidence/06-AC8-survivor-probes.png?raw=true)) `````````` |
| AC9 CI + contracts | ✅ | All 7 check runs success on `2554d83` (00). `git diff origin/main...HEAD -- shared/ migrations/00000[1-5]*` = 0 lines (09) |
| Docs | ✅ | README "DLQ replay": `--max-replays N` (default 3, `0` off), first-deploy `--dry-run`, "after `unpark`, the event gets N tries in total, counting the unpark's own publish", retention → re-ingest, `dlq parked`, `dlq unpark`, Reset line incl. `dlq_replay_parked` ([10](``````````` https://github.com/MaheshPulivarthi18/arxivlens-agents/blob/ba7fca8c0502622feab2ae0f3cc90c401c5adc73/agents/reviews/B-DLQ2/evidence/10-Docs-C4-readme.png?raw=true)). ``````````` The PRD OPS-2 note is pm-lead's, after merge |

### Design conditions
| Condition | Status | Evidence |
|---|---|---|
| C1 more mutation targets (M1b, M10–M13 with named tests) | ✅ code / ⚠ doc | Each has a named test that kills it (05). The design's test-plan AC8 row was **not** written back (finding 4) |
| C2 SQL mutants on Postgres | ✅ | M1b, M2, M3 and M6i ran against local PG16: all survive the unit-only column and are killed with PG16 (05) |
| C3 time budget | ✅ numbers / ⚠ PR body | `AC4: make test-full` step 15:21:43 → 15:22:42 (59 s) against `timeout-minutes: 20`; pytest total 57.76 s, which bounds the AC7 test. Its two polls took 0.6 s and 1.2 s. `-rA` prints no per-test duration (finding 6) |
| C4 README text | ✅ | (10) |
| C5 sequencing | ✅ | B-ASK #136 merged 14:40:43Z; the branch's first commit is 15:01:58Z, merge base = `c842611` (B-ASK). Open #139 also edits `README.md`, but at lines 163–170 (API table) vs this PR's 187–251, so no hunk overlaps (09) |

## PRD fit
Yes. OPS-2's replay now ends the corrupt-input loop that B-PIPE QA r1 finding 4 recorded (6/0 → 6/1 → 6/2). The stack shows `9999.00001` parked after one replay and run 3 publishing nothing for it. The operator sees `parked=K` and a paste-able `unpark:` command. Technical §8.2 holds: commit-after-process (unpark writes only after the ack, M10 killed), the parked row and the checkpoint in one transaction (M6/M6i killed), the lock on every write path (M7 killed), idempotent re-publish (same event_id, M11 killed). The schema change is additive only, with the `outcome` CHECK unchanged (03). Size is not a finding (Mahesh approved 1109 lines on 2026-11-30).

## Findings
1. **[blocking] The replay count's per-event unpark epoch is untested (mutant X2 survives).** In `internal/dlq/store.go` `ReplayCount`, dropping `AND p.event_id = $2` from the `max(p.unparked_at)` subquery survives every unit and integration test. With that mutant, unparking **any** event in the topic resets **every** event's count. On real PG16 the probe gives E's count `before=3 after F's unpark=0` (want 3) (06). Each unpark would then give every other poison event N more loops: the bug this ticket exists to stop, and it breaks the design invariant "at most N `replayed` rows per `(dlq_topic, event_id)` between two unparks" (Q1/Q2). `TestReplayCountUnpark_Integration` already writes a replayed row for event F, but it never unparks another event and never checks E's count afterwards. **Fix:** in that test, park and unpark a second event in the same topic, then assert that E's `ReplayCount` is unchanged. `TestQAProbeCountIdentity_Integration` in [08](```````````` https://github.com/MaheshPulivarthi18/arxivlens-agents/blob/ba7fca8c0502622feab2ae0f3cc90c401c5adc73/agents/reviews/B-DLQ2/evidence/08-harness-sources.txt ````````````) is one way to write it.
2. **[blocking] "A cancel after the unpark's publish ack still commits" is claimed but not tested (mutant X13 survives).** In `Manager.Unpark`, replacing `context.WithoutCancel(ctx)` with `ctx` in the `MarkUnparked` call survives every test, including `TestUnparkExpiredAndCancel`, whose second half exists for this case (design test plan: "a cancel after the publish ack (the unpark commit survives, via `WithoutCancel`)"). The cause: `fakeStore.MarkUnparked` ignores its ctx, while `fakeStore.MarkResolved` returns `ctx.Err()` "like pgx". With the real `PGStore` the mutant publishes the event, then fails with `context canceled`, and the event stays parked (`publishes=1 still-parked=1 count=0`) (06). **Fix:** make `fakeStore.MarkUnparked` return `ctx.Err()` first, as `MarkResolved` does. QA checked this exact change: the head still passes and X13 then fails `TestUnparkExpiredAndCancel` (06, last block).
3. **[nit] Cross-topic scoping of the same subquery (mutant X3 survives).** Dropping `p.dlq_topic = $1` lets E's unpark in another DLQ topic reset its count here (probe: `0`, want 3) (06). Event IDs rarely repeat across DLQ topics, so this is a nit, but the fix for finding 1 can cover it with one more line: unpark E in the test's existing `.other` topic and assert the count is unchanged.
4. **[nit] C1 write-back missing.** The design's AC8 test-plan row still lists only M1–M9. C1 says "Add these to the test plan's AC8 row (write back here at PR time)". Add M1b → `TestReplayCountUnpark_Integration`, M10 → `TestDLQUnparkCLI/publish fails → still parked…`, M11 → `…/parked copy decodes to another event_id`, M12 → `TestReplayParkDryRun/tally row`, M13 → `TestReplayParkCountErrorStops`, and M6's integration half → `TestMarkParkedAtomic_Integration`. Do it in this rework round.
5. **[nit] Ticket not updated at PR time.** `agents/tasks/B-DLQ2.md` Status still reads "Build starts after B-ASK merges". Notes have no PR-time entry: the PR number, the 1109-line size and Mahesh's 2026-11-30 approval of it, and the local verification.
6. **[nit] C3 numbers aren't in the PR body yet.** C3 asks for the test duration and the step total against 20 min "in the PR". The body says only "CI `Full stack` only". Numbers from the log: step 59 s; suite 57.76 s; AC7 polls 0.6 s + 1.2 s (04).
7. **[nit] Error text for the new commands.** `dlq parked` and `dlq unpark` reuse the replay deps closure (`cmd/arxivlens/main.go:376`) and `storeError`, so a missing Postgres reports "dlq replay needs a migrated PostgreSQL…" for a `parked`/`unpark` call. It's correct guidance, with the wrong command name.
8. **[spec] Two small ticket mismatches, for pm-lead.** (a) The ticket's Verification block still says "QA: mutants M1-M9" while AC8 lists M1–M13 + M1b. (b) C3 asks for `-rA / --durations`, but `stack.yml` runs only `-rA`, which prints no per-test duration. The suite total (57.76 s) is the tightest bound the log gives. Accept that bound, or add `--durations` in a later stack change.

## Missing tests
- Unpark of another event (same topic) and of the same event_id in another DLQ topic must leave E's count unchanged (findings 1, 3).
- `fakeStore.MarkUnparked` must honour ctx so that the cancel-after-ack row can fail (finding 2).
- Observation, not a finding: on CI the AC7 snapshot was empty (`{… 0, 0, 0}`), so only the delete half of the `finally` restore ran there. The re-insert half runs on a developer's non-empty local stack only.

## Mutation (risky code: DLQ replay checkpoints, locks, identity; local scratch copies, never pushed)
Full table and each mutant's diff: [05](````````````` https://github.com/MaheshPulivarthi18/arxivlens-agents/blob/ba7fca8c0502622feab2ae0f3cc90c401c5adc73/agents/reviews/B-DLQ2/evidence/05-AC8-mutants.txt `````````````). Harness sources (`mutants.py`, probe test, `run.sh`, `fixcheck.sh`, `mkcopy.sh`): [08](`````````````` https://github.com/MaheshPulivarthi18/arxivlens-agents/blob/ba7fca8c0502622feab2ae0f3cc90c401c5adc73/agents/reviews/B-DLQ2/evidence/08-harness-sources.txt ``````````````). Columns: unit (no PG) / full suite with `-tags integration` on PG16 / the named test alone. A build failure counts as INVALID (none occurred).

| Mutant | Unit | +PG16 | Named test (killed) |
|---|---|---|---|
| M1 `>=`→`>` threshold | killed | killed | `TestReplayParking/3_prior_rows_parks` |
| M1b count SQL `>=`→`>` | survived | killed | `TestReplayCountUnpark_Integration` |
| M2 count ignores `unparked_at` | survived | killed | `TestReplayCountUnpark_Integration` |
| M3 `Resolved` without parked | survived | killed | `TestParkedStore_Integration` (+ AC7 run 3 in CI) |
| M4 park a filter-skipped record | killed | killed | `TestReplayParkCheckpoint/filter-skipped…` |
| M5 parked counts toward `--limit` | killed | killed | `TestReplayParkCheckpoint/limit_1…` |
| M6 two writes (manager) | killed | killed | `TestReplayParkAtomic` |
| M6i parked INSERT outside tx (store) | survived | killed | `TestMarkParkedAtomic_Integration` |
| M7 unpark without lock | killed | killed | `TestDLQUnparkCLI/lock_held` |
| M8 oldest copy | killed | killed | `TestDLQUnparkCLI/publishes_newest…` |
| M9 `MaxReplays 0` parks | killed | killed | `TestReplayParking/MaxReplays_0_never_parks` |
| M10 unpark writes before Publish | killed | killed | `TestDLQUnparkCLI/publish_fails…` |
| M11 no identity guard | killed | killed | `TestDLQUnparkCLI/parked_copy_decodes…` |
| M12 no dry-run tally | killed | killed | `TestReplayParkDryRun/tally_row` |
| M13 count error read as 0 | killed | killed | `TestReplayParkCountErrorStops` |
| X1 tally in real runs too | killed | killed | `TestReplayParkDryRun` |
| **X2** subquery without `p.event_id` | **survived** | **survived** | — (finding 1) |
| **X3** subquery without `p.dlq_topic` | **survived** | **survived** | — (finding 3) |
| X4–X9 count/Parked/MarkUnparked/ON CONFLICT SQL | survived | killed | integration tests |
| X10 no per-event dedupe in `dlq parked` | killed | killed | `TestDLQParkedCLI` |
| X11 parked row without error_type | killed | killed | `TestReplayParking/latest_error_type_recorded` |
| X12 no retention Low check | killed | killed | `TestUnparkExpiredAndCancel` |
| **X13** unpark commit not `WithoutCancel` | **survived** | **survived** | — (finding 2) |
| X14 no shell quoting | killed | killed | `TestDLQParkRoundTrip/it's_E_1` |
| X15 negative `--max-replays` accepted | killed | killed | `TestReplayParkCountErrorStops` |

## Hand-off
FAIL → back to backend-engineer. Rework: findings 1 and 2 (test-only changes in `store_integration_test.go` and `manager_test.go`), plus nits 3–6 in this round where cheap. The next QA round re-runs X2, X3 and X13 with the harness from 08 and re-checks the AC8 table. Nits not fixed in this PR → appended to the ticket's `## Checklist` (no follow-up tickets).


---
_Generated by [Claude Code](https://claude.ai/code)_
