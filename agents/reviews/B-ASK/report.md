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
