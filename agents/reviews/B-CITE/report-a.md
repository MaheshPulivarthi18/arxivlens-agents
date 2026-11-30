<!-- Provenance: saved verbatim by the orchestrator from ArxivLens PR #139 comment 7283072706 (https://github.com/MaheshPulivarthi18/ArxivLens/pull/139#issuecomment-7283072706); the QA harness could not write this file. -->

[qa-reviewer] # QA report: B-CITE (part a) · PR #139 · round 1 · tier Large

**Verdict:** FAIL
**Reviewed commit:** `61525ca319ac810bf3ea241c81016bd13cbf98e7` (branch `agent/backend/B-CITE`, base main `c842611`) · **Date:** 2026-11-30
**Ticket:** `agents/tasks/B-CITE.md` (part a: AC1, AC2, AC6, Docs README rows; AC5 is post-merge) · **PRD:** Product PRD UI-5 (BibTeX export); ADR-0025 Option 1 (Accepted); HTTP API contract (AGENTS.md §2, additive change approved by ADR-0025)

I reviewed this from the ticket, the ADR, the diff, CI logs and my own runs. I did not use the developer's self-report as evidence. Evidence: `agents/reviews/B-CITE/evidence/a-*` (part c's files there use the `c-` prefix).

## Summary
The feature code is correct. On real pgvector (CI DB job), `/v1/search` hits carry `authors` in arXiv order and the UTC `published_year`. Unknown values are omitted from the JSON. Ranking SQL is byte-identical apart from the one added select line, and 14/14 local mutants were killed.

**The PR is still red in CI, so this is a FAIL.** The ADR-0010 eval-parity guard `tests/test_evals_data.py::test_rrf_pool_sql_mirrors_search_go` fails in both `Python M0 unit tests` and `Full stack` (`make test-full`). The fix is three lines in `tests/test_evals_data.py`, a path backend owns (see finding 1).

## Test results
| Check | Source | Result |
|---|---|---|
| Go (vet, gofmt, test, build) | CI job 141950196669 | **success** (`ok arxivlens/internal/query`) · [a-00](`` https://github.com/MaheshPulivarthi18/arxivlens-agents/blob/111a4aecde9e1e560a003c8297334f07b6aa18ab/agents/reviews/B-CITE/evidence/a-00-ci-checks.png?raw=true) `` |
| DB (migrate twice, HNSW plan + recall) | CI job 141950211480 (real `pgvector/pgvector:pg16`) | **success**: `--- PASS: TestSearchProvenancePaperMetadata (0.04s)`, `--- PASS: TestSearchProvenance (0.03s)` · [a-03](```` https://github.com/MaheshPulivarthi18/arxivlens-agents/blob/111a4aecde9e1e560a003c8297334f07b6aa18ab/agents/reviews/B-CITE/evidence/a-03-AC1-db-ci.png?raw=true) ```` |
| Python M0 unit tests | CI job 141950196780 | **failure**: `FAILED tests/test_evals_data.py::test_rrf_pool_sql_mirrors_search_go`, `1 failed, 370 passed, 2 skipped` · [a-01](````` https://github.com/MaheshPulivarthi18/arxivlens-agents/blob/111a4aecde9e1e560a003c8297334f07b6aa18ab/agents/reviews/B-CITE/evidence/a-01-ci-python-failure.png?raw=true). ````` Main `c842611`: success |
| Full stack (compose + make test-full) | CI job 141950196077 | **failure**: step `AC4: make test-full` fails with `1 failed, 520 passed, 2 skipped, 3 deselected`. It is the same test. The later `ING-6: crawl-loop` and `B-PIPE: dlq replay` steps were skipped as a result. `Known failure F1` behaved as usual (success) · [a-10](`````` https://github.com/MaheshPulivarthi18/arxivlens-agents/blob/111a4aecde9e1e560a003c8297334f07b6aa18ab/agents/reviews/B-CITE/evidence/a-10-ci-fullstack.png?raw=true) `````` |
| Frontend (lint, test, build) | CI job 141950195930 | success (no frontend change) |
| Agent ownership check | CI job 141950196610 | **success**: `Ownership OK for role=backend (268 changed lines)` |
| Ticket verification: `go test ./internal/query/ -run 'Search\|Citation\|Ask'`, `go test ./...`, `go vet ./...`, gofmt | Local: go1.25.1, scratch copy of the PR head that differs only in `go.mod` `replace` lines (pinned GitHub module clones) | all pass, `gofmt -l` empty · [a-05](``````` https://github.com/MaheshPulivarthi18/arxivlens-agents/blob/111a4aecde9e1e560a003c8297334f07b6aa18ab/agents/reviews/B-CITE/evidence/a-05-AC2-unit.png?raw=true) ``````` |
| `go test -tags integration -run Provenance` | Local PG16 with the pgvector stand-in shim (no HNSW index) | PASS. This is a logic check only; CI's DB job is the real pgvector proof · [a-04](```````` https://github.com/MaheshPulivarthi18/arxivlens-agents/blob/111a4aecde9e1e560a003c8297334f07b6aa18ab/agents/reviews/B-CITE/evidence/a-04-AC1-local-integration.png?raw=true) ```````` |
| `make test-unit` (Python half) | Local `pytest tests/test_evals_data.py` | **fails at the head** (`1 failed, 295 passed`) and passes at main `c842611` (`296 passed`) · [a-06](````````` https://github.com/MaheshPulivarthi18/arxivlens-agents/blob/111a4aecde9e1e560a003c8297334f07b6aa18ab/agents/reviews/B-CITE/evidence/a-06-py-local-repro.png?raw=true) ````````` |
| `make lint` | lint-go run locally (vet + gofmt clean); lint-fe not run locally because npm is unreachable | CI Frontend job is green |
| `make eval` | Not run: needs the stack and models. AC5 is post-merge by the ticket's design (nightly or dispatched `eval.yml`) | n/a. Retrieval SQL is unchanged apart from two read-only columns (see AC2 and mutants) |

## Acceptance criteria
| AC | Met? | Evidence |
|---|---|---|
| AC1 (a): on real Postgres, Ada/Alan + 2017-06-12 → those authors in order and `published_year == 2017`; NULL authors + `0001-01-01` → `Authors == nil`, `PublishedYear == 0`; test names quoted from the job log | ✅ | CI DB job 141950211480 log lines 1699-1705: `=== RUN TestSearchProvenancePaperMetadata`, `METADATA arxiv_id=meta.00001 authors=[]string{"Ada Lovelace", "Alan Turing"} published_year=2017`, `METADATA arxiv_id=meta.00002 authors=[]string(nil) published_year=0 json={…"version":1}` (no `authors`/`published_year` keys), `--- PASS: TestSearchProvenancePaperMetadata (0.04s)`, `--- PASS: TestSearchProvenance (0.03s)` ([a-03](`````````` https://github.com/MaheshPulivarthi18/arxivlens-agents/blob/111a4aecde9e1e560a003c8297334f07b6aa18ab/agents/reviews/B-CITE/evidence/a-03-AC1-db-ci.png?raw=true)). `````````` Extra rows cover: a NULL array element is dropped (`meta.00003`); `'{}'` → nil, and the year is taken in UTC under an `Asia/Kolkata` session zone (`meta.00004` → 2016); 1990 → 0 (`meta.00005`). The test uses the production path `HybridSearch → fetchCandidates`. The same results locally on the shim: [a-04](``````````` https://github.com/MaheshPulivarthi18/arxivlens-agents/blob/111a4aecde9e1e560a003c8297334f07b6aa18ab/agents/reviews/B-CITE/evidence/a-04-AC1-local-integration.png?raw=true) ``````````` |
| AC2 (a): a hit with no authors/year marshals with **no** `authors`/`published_year` keys; ranking unchanged (the `search.go` diff touches only the select list, struct and scan); existing search/rerank tests pass unmodified | ✅ | `TestSearchHitPaperMetadataJSON` (5 rows, forbids the keys) and `TestPaperMetadata` (7 rows, incl. 1990/1991/year 1/negative) pass ([a-05](```````````` https://github.com/MaheshPulivarthi18/arxivlens-agents/blob/111a4aecde9e1e560a003c8297334f07b6aa18ab/agents/reviews/B-CITE/evidence/a-05-AC2-unit.png?raw=true)). ```````````` The `search.go` diff ([a-02](````````````` https://github.com/MaheshPulivarthi18/arxivlens-agents/blob/111a4aecde9e1e560a003c8297334f07b6aa18ab/agents/reviews/B-CITE/evidence/a-02-scope.png?raw=true `````````````)) has the 2 struct fields, 1 outer-SELECT line, the scan and the `paperMetadata` helper + `firstArxivYear` const. That helper is the scan mapping the ticket asked for. `vectorHitsSQL`, both RRF arms, `rrf_score`, joins, `ORDER BY` and `LIMIT` are unchanged: `TestSearchSQLOuterSelectOnly` still compares against the **unchanged** golden SQL after removing exactly one `metaColumn`. `search_test.go` has 0 removed lines. The edits to `search_provenance_test.go` only teach the column/scan guards the new line; they are not loosened (M1/M2/M3/M11-M14 are killed by them). There is one SQL source for `SearchHit` (`fetchCandidates`) |
| AC5: eval after merge | ⏳ post-merge | Out of this PR's gate by the ticket. pm-lead should compare the `/v1/search p50/p95` line before and after (ADR-0025 Consequences) |
| AC6 (a): ownership green; `Go` and `DB` jobs green; `git diff origin/main -- migrations/ shared/` empty | ❌ | Ownership ✅, Go ✅, DB ✅. `migrations/`, `shared/`, `server.go`, `rag.go`, `rag_test.go` are untouched ✅ ([a-02](`````````````` https://github.com/MaheshPulivarthi18/arxivlens-agents/blob/111a4aecde9e1e560a003c8297334f07b6aa18ab/agents/reviews/B-CITE/evidence/a-02-scope.png?raw=true)). `````````````` **But CI is not green:** `Python M0 unit tests` and `Full stack` fail (finding 1). DoD §4.2 requires `make test-unit` to pass in CI |
| Docs (a): README API rows for `/v1/search` hits and `/v1/ask` citations, with "paper metadata from arXiv; omitted when unknown" | ✅ | README lines 166-167 add `authors?, published_year?` to both rows, plus that sentence and the ADR-0025 reference. The DLQ section is untouched. See finding 3 on the `/v1/ask` row's timing |

## PRD fit
The change serves UI-5. It is the data half of "the `.bib` export has authors". The two fields are additive, optional and omitted when unknown, which matches ADR-0025 Option 1, so existing clients are unaffected. Users see value only after part b (`Citation` copies the fields) merges. Part c already consumes them.

## Findings
1. **[blocking] [bug] CI red: the ADR-0010 eval-parity guard fails.** `tests/test_evals_data.py::test_rrf_pool_sql_mirrors_search_go` checks that production `hybridSearchSQL` equals the eval's `RRF_POOL_SQL` after a fixed allow-list of differences (`_GO_TO_EVAL_SQL`, `tests/test_evals_data.py:343-361`). The new outer-SELECT line `array_remove(p.authors, NULL) AS authors, EXTRACT(YEAR FROM p.published_at AT TIME ZONE 'UTC')::int AS published_year,` is not on that list. Quoted from CI job 141950196780:
   ```
   - .content, array_remove(p.authors, NULL) AS authors, EXTRACT(YEAR FROM p.published_at AT TIME ZONE 'UTC')::int AS published_year, COALESCE(1.0/(60 + v.rank), 0) + …
   + .content, COALESCE(1.0/(60 + v.rank), 0) + …
   FAILED tests/test_evals_data.py::test_rrf_pool_sql_mirrors_search_go
   1 failed, 370 passed, 2 skipped in 10.35s
   ```
   The same test fails `AC4: make test-full` in the Full stack job ([a-10](``````````````` https://github.com/MaheshPulivarthi18/arxivlens-agents/blob/111a4aecde9e1e560a003c8297334f07b6aa18ab/agents/reviews/B-CITE/evidence/a-10-ci-fullstack.png?raw=true)). ``````````````` I reproduced it locally; it passes on main ([a-06](```````````````` https://github.com/MaheshPulivarthi18/arxivlens-agents/blob/111a4aecde9e1e560a003c8297334f07b6aa18ab/agents/reviews/B-CITE/evidence/a-06-py-local-repro.png?raw=true)). ````````````````
   - **Fix:** extend the outer-SELECT entry of `_GO_TO_EVAL_SQL` the same way RET-2 (`p.version`) and ING-11b (`page`) did. Also update its comment to say the eval doesn't need authors/year (B-CITE). Do **not** touch `evals/` or `RRF_POOL_SQL`: the eval only needs `(id, arxiv_id, content)`.
   - **This is not a weakening:** the allow-list entry must still match exactly once, and the arms, `rrf_score` and `ORDER BY` still have to be identical.
   - **Checked in a scratch copy (not pushed):** that 3-line change makes the file pass (`296 passed, 1 skipped`) ([a-09](````````````````` https://github.com/MaheshPulivarthi18/arxivlens-agents/blob/111a4aecde9e1e560a003c8297334f07b6aa18ab/agents/reviews/B-CITE/evidence/a-09-fix-probe.png?raw=true)). `````````````````
   - **Path:** `tests/` is in the backend's owned paths.
   - **Before re-review:** run `make test-py-light` (or at least `pytest tests/test_evals_data.py`), not just `go test`.
2. **[spec] The ticket's part a scope missed the eval SQL mirror.** "Tests: `search_provenance_integration_test.go` … and `search_test.go`" doesn't mention that any change to `hybridSearchSQL` also needs the ADR-0010 parity allow-list in `tests/test_evals_data.py`. pm-lead could add a line to `agents/area-notes/internal.md` (via a rules PR), so the next `search.go` SQL ticket names it up front.
3. **[spec] The README `/v1/ask` row documents fields that `/v1/ask` won't return until part b merges.** The ticket tells part a to edit both rows. Because the fields are optional ("omitted when unknown"), the row is not strictly false. But between the merges of part a and part b, every `/v1/ask` citation omits them, even for papers whose authors are known. pm-lead should decide: accept the window (b is next in line), or have part b add the `/v1/ask` half. I'm not counting this against the PR, because it follows the ticket.
4. **[nit] The real-DB order check can't detect a sort.** The AC1 author pair `{'Ada Lovelace','Alan Turing'}` is already in alphabetical order. A mutant that returns authors *sorted* (M3: `ARRAY(SELECT a FROM unnest(p.authors) a WHERE a IS NOT NULL ORDER BY a)`) passes `TestSearchProvenancePaperMetadata` on the shim. Only the golden-string guard `TestSearchSQLOuterSelectOnly` kills it ([a-07](`````````````````` https://github.com/MaheshPulivarthi18/arxivlens-agents/blob/111a4aecde9e1e560a003c8297334f07b6aa18ab/agents/reviews/B-CITE/evidence/a-07-mutants.png?raw=true)). `````````````````` A non-alphabetical seed row (e.g. `ARRAY['Alan Turing','Ada Lovelace']` on `meta.00005` or a new row) would make "arXiv order" a behavioural check. It can be fixed in the rework round or added to the Checklist.

## Missing tests
- A non-alphabetical author order on real Postgres (finding 4).
- Nothing else is missing. NULL/empty/NULL-element arrays, a NULL date, zero time, 1990/1991, a negative year, UTC under a non-UTC session zone, and key absence in JSON are all covered.

## Mutation (ranking + the new SQL/scan/mapping; scratch copy of `61525ca`, never pushed)
Harness: `tools/mutants.py`. Each mutant is one exact-string replacement in `internal/query/search.go`. For each one I ran the full unit suite (`go test ./internal/query/`) and the integration tests (`TestSearchProvenancePaperMetadata`, `TestSearchProvenance` on local PG16 + shim) **separately**. A vet/build failure counts as INVALID, never as KILLED. The control (unmutated) passed both. Sources: [a-08](``````````````````` https://github.com/MaheshPulivarthi18/arxivlens-agents/blob/111a4aecde9e1e560a003c8297334f07b6aa18ab/agents/reviews/B-CITE/evidence/a-08-mutation-harness.png?raw=true). ``````````````````` Results: [a-07](```````````````````` https://github.com/MaheshPulivarthi18/arxivlens-agents/blob/111a4aecde9e1e560a003c8297334f07b6aa18ab/agents/reviews/B-CITE/evidence/a-07-mutants.png?raw=true). ````````````````````

| Mutant | Result | Killed by |
|---|---|---|
| M1 drop `array_remove` (NULL element) | KILLED | unit `TestSearchSQLOuterSelectOnly` + integ `TestSearchProvenancePaperMetadata` |
| M2 year in session zone, not UTC | KILLED | unit OuterSelectOnly + integ (meta.00004) |
| M3 authors sorted, not arXiv order | KILLED | unit OuterSelectOnly only. **integ passes** (finding 4) |
| M4 `< 1991` → `<= 1991` | KILLED | unit `TestPaperMetadata` only (no 1991 row in integ; fine) |
| M5 `firstArxivYear` 1991 → 1 | KILLED | unit + integ |
| M6 empty authors kept as `[]` | KILLED | unit + integ |
| M7 / M8 drop `omitempty` (authors / published_year) | KILLED | unit `TestSearchHitPaperMetadataJSON` + integ |
| M9 mapping call removed after scan | KILLED | integ only (CI DB job runs it) |
| M10 pre-1991 year passed through | KILLED | unit + integ |
| M11 scan order authors↔year | KILLED | unit `TestSearchSQLColumnsMatchScan` + integ |
| M12 ranking: `ORDER BY rrf_score ASC` | KILLED | unit OuterSelectOnly |
| M13 ranking: drop the keyword arm from `rrf_score` | KILLED | unit OuterSelectOnly |
| M14 year from `updated_at` | KILLED | unit + integ |

14/14 killed, 0 invalid.

## Scope
Changed: `README.md`, `internal/query/search.go`, `search_metadata_integration_test.go` (new), `search_provenance_test.go`, `search_test.go` (+261/−7). All are in backend's owned paths, inside part a's scope, with no ticket/review/doc leakage. `server.go`, `vectorHitsSQL`, migrations and `shared/` are unchanged ([a-02](````````````````````` https://github.com/MaheshPulivarthi18/arxivlens-agents/blob/111a4aecde9e1e560a003c8297334f07b6aa18ab/agents/reviews/B-CITE/evidence/a-02-scope.png?raw=true)). ````````````````````` The diff is larger than the ~90-line estimate because of the 149-line integration test. That's acceptable and well under the 800-line cap.

## Hand-off
FAIL → back to backend-engineer (rework round 1). Fix finding 1 in this PR; finding 4 can be fixed here or appended to `## Checklist`. Findings 2-3 go to pm-lead. Re-review checks: CI `Python M0 unit tests` and `Full stack` green on the new head, `_GO_TO_EVAL_SQL` changed only in the outer-SELECT entry, and `evals/` untouched.

---
_Generated by [Claude Code](https://claude.ai/code)_
