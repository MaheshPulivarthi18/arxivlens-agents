> Provenance: qa-reviewer's harness refused to write this file. The text below is the reviewer's report, saved verbatim by the orchestrator on 2026-11-29. Evidence: commit `eb2fc34`.

# QA report — B-ASK · PR #136 · round 1 · tier Large

**Verdict:** PENDING (PASS-pending-eval): AC1–AC9, AC11 and AC12 pass with no blocking findings. AC10 waits on eval run 46256581005 (still `pending` at 11:25 UTC). It becomes PASS once that run meets AC10 against nightly 46161068211.
**Reviewed commit:** `4b696a5` (base `41956e9`) · **Date:** 2026-11-29
**Ticket:** `agents/tasks/B-ASK.md` · **PRD:** Product QA-5, QA-6; Technical §7.2; ADR-0011 (decided "refuse with evidence"); ADR-0003/0018 refusal shape
**Evidence:** https://github.com/MaheshPulivarthi18/arxivlens-agents/tree/eb2fc345138f17a0c9ded51c5539b64c1febe07c/agents/reviews/B-ASK/evidence

## Test results
| Check | Source | Result |
|---|---|---|
| Go (vet, gofmt, test, build) | CI job 141322956882 | success (`ok arxivlens/internal/query`): 00, 12 |
| Python M0 unit tests | CI | success: 00 |
| Frontend (lint, test, build) | CI | success: 00 |
| Agent ownership check | CI | success: 00 |
| Full stack (compose + make test-full) | CI run 46255468409 | success: 00 |
| DB (migrate twice, HNSW plan + recall) | CI | success: 00 |
| Ticket verification commands | local, Go 1.24 stub module | vet ok; all `internal/query` tests pass; coverage 99.1 %: 02, 04, 05, 11 |
| `make test-unit` / `make lint` | not run locally: no Go 1.25, and the proxy refuses proxy.golang.org | CI equivalent is green |
| `make eval` (AC10) | CI run 46256581005 | **PENDING** (dispatched 11:18 UTC, not started at 11:25 UTC). Baseline: nightly 46161068211 (`213416b`, success) |

## Acceptance criteria
| AC | Met? | Evidence |
|---|---|---|
| AC1 outage refusal, full path | ✅ | `TestAskRelevanceUnavailable/quick=false` (02). It uses an LLM-configured service and a fake searcher returning 6 zero-score hits out of pool order. It asserts the reason, the exact text, `TraceID != ""`, and non-nil evidence `[1 2 3 4 5]` with markers 1..5, each `unverified`, `!Supported`, `Score` 0 and no quote. It also asserts `Claims nil`, `AnswerKind ""`, `PromptVersion ""`, zero `VerifyClaims`/`Rerank`/LLM calls, and a counts-only log line. The `Score == 0` assertion is vacuous (nit 1). |
| AC2 quick path | ✅ | `quick=true` subtest: same assertions plus `SynthesisAvailable == false`. The trigger runs before the Quick/LLM branch. |
| AC3 paper cap | ✅ | `TestAskRelevanceUnavailablePaperCap` asserts exact IDs `[1 2 5 6 3]` (without `diversify`: `[1 2 3 4 5]`). M4 is killed by exactly this test. |
| AC4 scored pool still answers | ✅ | `TestFilterRelevantHits` has rows for 0, −0.1 and 0.44 (all dropped), 0.45 (kept), and the 0.45-among-zeros row. `TestAskScoredPoolStillAnswers` answers `quoted` and cites only chunk 2. M1, M2 and X2 are killed. |
| AC5 normal refusals unchanged | ✅ | Seven refusal tests have function bodies byte-identical to main (03), and all pass (04). X1 is killed by the `no hits` row. |
| AC6 "Appendices" | ✅ | All six new rows pass, and the existing `Appendix A` rows stay green. M6, M7 and X7 are killed. False positives: the match is the substring `appendices`, and "Appending"/"Appendice" are pinned as kept. The aux rule is correctly not applied to the evidence (X6 killed). |
| AC7 contract | ✅ | `server.go`, `thresholds.json` and `shared/` are unchanged. No `json:` tag line was added or removed; only the `RefusalReason` doc comment changed. The README row lists `relevance_unavailable` with the ticket's clause, and only 1 README line changed (07). `TestAskResponseShapeAndConstructor` is unchanged and passes. |
| AC8 | ✅ | `git grep` exits 1 with no match (06). |
| AC9 | ✅ | `rag.go` 448/452 = 99.1 %. `AskWith`, `anyRerankScore`, `relevanceUnavailable`, `filterRelevantHits` and `isAuxiliarySection` are each at 100 % (05). |
| AC10 | ⏳ PENDING | Run 46256581005. Still to check: `GATE: PASS`; gated rows ≥ nightly 46161068211; no `relevance_unavailable` key in `refusal_reason counts`; `ask_error_count` no higher than the nightly. |
| AC11 | ✅ | 6/6 check runs succeeded, including Full stack (00, 12). |
| AC12 | ✅ | M1–M7: 7/7 killed; 14/15 overall (10). |
| Docs | ✅ (this PR's part) | README row. The PRD §7.2 / QA-5 updates are pm-lead's after merge. |

## Specific checks requested
- **Trigger.** The check is strictly `> 0`, and it also needs `len(hits) > 0`. Production Ask always reranks, and scores stay at 0 only on the logged fallback. `api.py:98-99` takes the sigmoid in fp32 even on the fp16 path, so a healthy reranker returning exact 0 for the whole pool is unrealistic. AC10 checks this in CI.
- **Cap, evidence, no calls, log.** Evidence is sorted by pool rank, then `diversify(5, 2)`, then cut to `maxCitations`, each citation `unverified` with score 0. The counting fakes show zero verify, rerank and LLM calls. The log line is counts only, and the leak list covers "secret question".
- **HTTP contract.** Only the new `refusal_reason` value and the README row change.
- **Eval scripts.** An unknown reason classifies as `error`: it counts in `ask_error_count` (gated at 0) and shows in `refusal_reason_counts` (09). That is sensible: an outage is never scored as a correct refusal.
- **Tests weren't weakened.** Only `TestFilterRelevantHits` (the ticket-mandated flip plus new rows) and `TestCitationQuote` changed; `TestAskRerankFallbackLogsResponseTraceID` changed only in its comment. The `TestCitationQuote` fixture edits are justified. With them reverted on HEAD, the zero-score-only fixture hits the new refusal and row (d)'s chunk 1 is dropped by the new `<= 0` rule. Those rows then fail on relevance rather than on quote matching (08). The assertions are unchanged.
- **Scope.** The PR touches `README.md`, `rag.go` and `rag_test.go`, all owned by ai-engineer, and the ownership check is green. It is 193+/17−, over the ~110 estimate but well under the 800 limit; the spec says not to split. No out-of-scope file is touched.

## PRD fit
This delivers QA-5 / principle 2 during reranker outages: the answer is withheld, and the found passages are shown as `unverified` with their PDF links. QA-6 now treats "Appendices" like "Appendix A". Known limit, as the ticket says: while the bi-encoder fallback in `api.py` exists, a cross-encoder that failed to load returns dot products that can be > 0, so this refusal won't fire. That is the open ADR-0011 sub-question, not a defect of this PR.

## Findings
1. [nit] **Surviving mutant X5**: the evidence score `0` → `h.RRFScore` survives because the `poolHit` fixtures leave `RRFScore` at 0, so AC1's `Score == 0` assertion can't fail. Fix: give `poolHit` a non-zero `RRFScore`, e.g. `1.0/float64(60+rank)`.
2. [nit] In the README row, the new value sits inside "When nothing is supported … `citations` lists the relevant passages". A separate sentence for `relevance_unavailable` would be clearer.
3. [nit] `TestAskRerankFallbackLogsResponseTraceID` is the only test that drives the real fallback into Ask, but it doesn't assert `RefusalReason == "relevance_unavailable"`. M1 and M2 still kill it through the citation markers.
4. [spec] AC4's "trigger mutant fails a named test" row can't live in `TestFilterRelevantHits`, because the trigger is in `AskWith`. The `AskWith` tests cover it (they kill M1, M2 and X2). pm-lead may want to reword the AC.

## Missing tests
- A non-zero `RRFScore` in the outage fixtures (nit 1).
- `maxCitations <= 0` on the outage path (optional).

## Mutation (local stub module, never pushed)
| Mutant | Result | Killed by |
|---|---|---|
| M1 trigger `>0`→`>=0` | killed | TestAskRelevanceUnavailable (both), …PaperCap, …TriggerIsStrictlyPositive, TestAskRerankFallbackLogsResponseTraceID |
| M2 delete trigger | killed | same set as M1 |
| M3 `unverified`→`unsupported` | killed | TestAskRelevanceUnavailable |
| M4 drop `diversify` | killed | TestAskRelevanceUnavailablePaperCap |
| M5 filter back to `>0 &&` | killed | TestFilterRelevantHits (zero/negative/only-scored rows), TestAskScoredPoolStillAnswers |
| M6 drop `appendices` | killed | TestFilterRelevantHits/appendices_*, online_appendices_dropped |
| M7 `appendi` | killed | appending_is_not_an_appendix, appendice_is_not_appendices |
| X1 no `len(hits)>0` | killed | TestAskRefusesWhenNothingPasses/no_hits |
| X2 trigger reads `hits[0]` only | killed | TestAskScoredPoolStillAnswers |
| X3 no poolRank sort | killed | TestAskRelevanceUnavailable |
| X4 no maxCitations cut | killed | TestAskRelevanceUnavailable, …PaperCap |
| X5 score `0`→`RRFScore` | **survived** | finding 1 |
| X6 aux rule applied to evidence | killed | TestAskRelevanceUnavailable |
| X7 case-sensitive `appendices` | killed | TestFilterRelevantHits/appendices_* |
| X8 reason→`verification_unavailable` | killed | TestAskRelevanceUnavailable, …PaperCap, …TriggerIsStrictlyPositive |

**14/15 killed.** One more mutant I drafted (`:=` → `var … = make`) was equivalent by construction, so I dropped it before the recorded run.

## Hand-off
When run 46256581005 meets AC10 against nightly 46161068211, this becomes **PASS** and goes to pm-lead. If `relevance_unavailable` shows up in its `refusal_reason counts`, or any gated metric drops below the nightly, it becomes **FAIL** and goes back to ai-engineer. Nits 1–3 can be fixed in this PR or added to the ticket's `## Checklist`.

> Provenance: the Round 2 section below is the qa-reviewer's text, saved verbatim by the orchestrator, because the harness refused the write. Evidence: commit `3764786`.

## Round 2 — PR #136 @ `b604baf` (delta from `4b696a5`: `78caccf`, `3f71f00`, `b604baf`) · 2026-11-29

**Verdict:** PENDING (PASS-pending-eval). No blocking findings; round-1 nits 1–3 are fixed, and the ADR-0011 sub-decision (remove the bi-encoder fallback) is implemented and verified. AC10 waits on eval run 46261081886 on b604baf (in progress at 12:18 UTC, seeding). The stale run 46256581005 is cancelled.
**Evidence:** https://github.com/MaheshPulivarthi18/arxivlens-agents/tree/3764786b74282fa2e429549cb531eeb57e842168/agents/reviews/B-ASK/evidence (`r2-*`)

### Test results (b604baf)
| Check | Source | Result |
|---|---|---|
| Go, Python M0, Frontend, Agent ownership, DB, Full stack | CI | all 6 succeeded (r2-00). Python M0 `make test-py-ml`: 81 passed, 2 skipped (r2-12) |
| Go vet + `internal/...` tests | local Go 1.24 stub module | ok; `rag.go` is unchanged since round 1 (r2-01, r2-04) |
| api.py tests (PR tests copied verbatim, torch/transformers/fastapi stubbed, real pydantic) | local | 11 passed (r2-05; provenance r2-10) |
| AC10 eval | CI run 46261081886 | **PENDING**. Same criteria as round 1, against nightly 46161068211 (r2-11) |

### Delta review
- **Round-1 nits.**
  - Nit 1 (fixed): `poolHit` now sets `RRFScore = 1/(60+rank)`, so X5 is killed (r2-04).
  - Nit 2 (fixed): the README has a separate `relevance_unavailable` sentence that names the 503 and says there is no bi-encoder fallback.
  - Nit 3 (fixed): `TestAskRerankFallbackLogsResponseTraceID` now asserts `RefusalReason == "relevance_unavailable"`.
  - `rag.go` is untouched.
- **Checklist item (Mahesh, 17:18 IST).** In `api.py` (r2-02):
  - `/internal/rerank` raises 503 "Reranker model not ready" when the model **or** the tokenizer is None.
  - The 503 is raised **before** the `try`, so the `except Exception` → 500 branch can't swallow it.
  - Empty passages still return `[]`.
  - The `load_models` except now resets both globals, so a partial load (tokenizer loaded, then `.to()`/`.half()` fails) leaves nothing half-loaded, and `/healthz` `reranker` is now accurate.
  - numpy and the dot-product path are removed.
  - All three spec bullets are met, including the no-download tests that mock the globals.
- **End to end** (scratch-only Go test, never pushed; r2-03). The real `EmbedClient` gets a 503 with `{"detail":"Reranker model not ready"}` from an `httptest` server and returns `rerank service returned status 503: …`. Then:
  - `rerankAndSort` logs `rerank fallback reason="rerank error"` and leaves the scores at 0.
  - `AskWith` returns `relevance_unavailable` with 3 `unverified` citations and the ADR-0011 text, on both the quick and full paths, with no verifier or extractor calls.
  - Control: a 200 response with scores of 0.9 gives a quoted answer.
- **Other callers of the old 200** (r2-09):
  - `EmbedClient.Rerank` (client.go:93) is used by search and the extractor; any non-200 is an error, which triggers the fallback.
  - `scripts/evaluate_retrieval.py` already requires `/healthz` `reranker: true` and raises `RerankError` on a failed POST, so it fails closed.
  - No frontend or other consumer.
- **Tests not weakened** (r2-07, r2-08).
  - The only removed test is `test_rerank_bi_encoder_fallback_is_not_serialized_behind_an_in_flight_ingest`, which pinned the deleted fallback. The 503 path takes no lock.
  - It is replaced by `test_rerank_without_cross_encoder_is_503_not_a_bi_encoder_fallback`, parametrized over 3 model/tokenizer combinations.
  - Added: `test_rerank_load_models_partial_failure_leaves_no_cross_encoder`. One assertion message is updated to the new log text.
  - The `_patch_load_models` `model.half = lambda: model` fixture fix **strengthens** a test. CI on `3f71f00` failed `test_rerank_load_models_moves_cross_encoder_to_embedder_device` (`assert None is <_FakeRerankModel>`). On main that test passed vacuously: the fake had no `.half()`, the AttributeError was swallowed, and the half-loaded model stayed set. That is the very state the reset removes; the test now exercises a real successful load.
- **Scope.** The delta touches README, `rag_test.go`, `api.py`, `tests/test_m0.py` and `tests/test_verify.py`, all ai-engineer paths, and the ownership check is green. The PR total is 241+/56− (297), under 800.

### Mutation, round 2 (local only, never pushed)
`api.py`, using the PR tests copied verbatim. Negative control: the r2 tests fail 5 times against 4b696a5's `api.py` (r2-06).

| Mutant | Result | Killed by |
|---|---|---|
| A1 503 moved inside the try (→ 500) | killed | test_rerank_without_cross_encoder_is_503… [3 params] |
| A2 model+tokenizer reset removed | killed | test_rerank_load_models_partial_failure_leaves_no_cross_encoder |
| A2b reset only the model | killed | same |
| A2c reset only the tokenizer | killed | same |
| A3 no cross-encoder → 200 with empty scores | killed | test_rerank_without_cross_encoder_is_503… [3 params] |
| A4 guard `or` → `and` | killed | …_503…[False-True], [True-False] |
| A5 503 guard before the empty-passages return | killed | …_503… [3 params] |
| A6 bi-encoder fallback restored | killed | …_503… [3 params] |
| A7 status 503 → 500 | killed | …_503… [3 params] |

Go round-1 set re-run on b604baf: **15/15 killed**, with X5 now killed (r2-04). Round 2 total: **24/24**.

### Findings (round 2)
1. [nit] The `scripts/evaluate_retrieval.py:95,104,406` docstring and comments still say `/internal/rerank` "uses bi-encoder dots" or has a "bi-encoder fallback". The guard is still useful, but the wording is stale. #131 (B-QUAL) changes `scripts/evaluate_*.py`, so this goes on the ticket `## Checklist` rather than into this PR. (`rag_test.go:1607`'s "a bi-encoder can return <= 0" comment is the same small staleness.)
2. [spec] for pm-lead: after merge, the PRD docs PR should also record that `/internal/rerank` has no bi-encoder fallback (Technical PRD §7.2 / embedder API).

### Hand-off
Once eval run 46261081886 shows `GATE: PASS`, every gated row at or above nightly 46161068211 (or explained by "Appendices" case IDs), no `relevance_unavailable` key in `refusal_reason counts`, and `ask_error_count` no higher than the nightly, this becomes **PASS** and goes to pm-lead. Otherwise it is **FAIL** and goes back to ai-engineer.

---

# PM review (B-ASK) · PR #136 · head `b604baf1bd020ceb2ecd7ee9ad4f6f15339986c5` · 2026-11-29

**Verdict: APPROVE.** QA round 2 was PASS-pending-eval with 24/24 mutants killed. The pending item, AC10, is now met:
- eval run 46261081886 on `b604baf` concluded **success**;
- `make eval` ran 12:56:33 → 13:35:23Z (38m50s of 75);
- it ended `GATE: PASS`, and every gated row **equals** nightly 46161068211 (`213416b`): rerank 1.0, coverage 1.0, Recall@5 0.9850, beats 1.0, citations 1.0, refusals 1.0, ask_errors 0. The rerank MRR/NDCG@5 of 0.9765/0.9707 is the same too;
- `refusal_reason counts : {}`, so `relevance_unavailable` never fired on a healthy reranker (r3-pm-13, r3-pm-14).

**Mergeable:** `mergeable_state: clean` onto `main` `c2011a8` (after #131 and #137). All 7 check runs on `b604baf` are success (r3-pm-15).

I opened every evidence file: 00–12, r2-00 to r2-12, and the three new r3-pm-13 to r3-pm-15, which I rendered from the live run, the REST API and `gh run view --log` with `app/` at `b604baf`.

## Acceptance criteria (final)
| AC | Met? | Evidence |
|---|---|---|
| AC1 outage refusal, full path | ✅ | `TestAskRelevanceUnavailable/quick=false`: exact ADR-0011 text, `relevance_unavailable`, unverified evidence with markers 1..5, zero verify/rerank/LLM calls (02). `Score == 0` is no longer vacuous: X5 is killed after r2 (r2-04) |
| AC2 quick path | ✅ | `quick=true` subtest, `SynthesisAvailable == false` (02) |
| AC3 paper cap | ✅ | `…PaperCap` exact IDs `[1 2 5 6 3]`; M4 killed (02, 10) |
| AC4 scored pool still answers | ✅ | `TestFilterRelevantHits` rows 0 / −0.1 / 0.44 / 0.45; `TestAskScoredPoolStillAnswers`. The trigger mutants M1, M2 and X2 are killed by the `AskWith` tests (AC4 wording amended; see below) |
| AC5 normal refusals unchanged | ✅ | 7 refusal test bodies byte-identical to main, all pass (03, 04) |
| AC6 "Appendices" | ✅ | 6 rows; M6, M7 and X7 killed (02, 10) |
| AC7 contract | ✅ | `server.go`, `thresholds.json` and `shared/` diffs are empty (I re-checked: 0 lines). No JSON tag changes. The README gets a separate `relevance_unavailable` sentence (07, r2-02) |
| AC8 | ✅ | `git grep EarlyRefusalThreshold` at `b604baf`: none (06; re-checked) |
| AC9 | ✅ | `rag.go` 99.1%, and the new functions are at 100% (05) |
| AC10 eval | ✅ | Run 46261081886: `GATE: PASS`, gated rows = nightly, no `relevance_unavailable`, ask_errors 0 (r3-pm-13, r3-pm-14) |
| AC11 CI | ✅ | 7/7 success on `b604baf`, including Full stack and eval (r3-pm-15, r2-00, r2-12) |
| AC12 mutation | ✅ | Go M1–M7 plus X1–X8: 15/15. `api.py` A1–A7 (with A2b/A2c): 9/9. Total **24/24** (10, r2-04, r2-06) |
| Checklist: ADR-0011 sub-decision | ✅ | Mahesh, 17:18 IST, "as recommended", recorded in ADR-0011 on `main`. `/internal/rerank` returns 503 without the model or tokenizer, raised before the `try`; the bi-encoder path is removed; a partial load resets both globals. The end-to-end scratch test shows 503 → ADR-0010 fallback → `relevance_unavailable` (r2-02, r2-03, r2-05) |
| Docs | ✅ (PR part) | README `/v1/ask` row. The PRD part is mine after merge (Checklist) |

**AC4 amended** (QA r1 [spec] 4): the "trigger mutant fails a named test" row lives in the `AskWith` tests (`TestAskScoredPoolStillAnswers`, `TestAskRelevanceUnavailable*`), not in `TestFilterRelevantHits`, because the trigger is in `AskWith`.

## ADR-0011 and PRD fit
- **Decision followed exactly.** When no rerank score exists, `/v1/ask` refuses with evidence in the ADR-0003 shape: the passages are shown `unverified` with their PDF links, and no answer is written. That is Product PRD §7 principle 2 and QA-5, now true during reranker outages, which previously answered from about 20 unchecked hits.
- **The sub-decision closes the hole I flagged in the spec.** A cross-encoder that failed to load now gives 503, not dot products > 0, so the refusal fires in that case too.
- **QA-6:** "Appendices" gets the 0.70 bar like "Appendix A".
- **Contract.** The only contract change is the new `refusal_reason` value, covered by Accepted ADR-0011. Clients already handle it: the frontend shows the server text, and the eval counts it as an error.
- **Scope and size.** 297 changed lines in 6 files, all ai-engineer paths, against an estimate of ~110. The growth is the `api.py` sub-decision (~30 lines plus tests) and the r2 test fixes. No extra scope.

## Checklist (left on the ticket, not blocking)
- The QA r2 nit (stale "bi-encoder" comments in `scripts/evaluate_retrieval.py` and `rag_test.go:1607`) is now unblocked because #131 has merged. It's a 3-line comment fix for ai-engineer's next PR that touches those files.
- pm-lead's PRD docs PR, after this merges: Technical §7.2 (outage refusal, "appendix/appendices", no bi-encoder fallback) and the QA-5 note.

## Raise
After this report, the ticket and the board are committed here:
1. #136's body is rewritten with the per-AC evidence table, pinned to this repo's commit;
2. the PR is marked ready for review;
3. the `ready-to-merge` label is added.

Merge note: B-CITE part a (backend) and B-DLQ2's build start after this merges (`README.md`).

Evidence (PM): r3-pm-13-eval-pass · r3-pm-14-eval-vs-nightly · r3-pm-15-mergeable-ci
