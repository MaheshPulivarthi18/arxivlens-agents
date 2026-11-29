# B-ASK: `/v1/ask` refuses with evidence when the relevance check is down, and "Appendices" counts as auxiliary

| | |
|---|---|
| **Owner** | ai-engineer |
| **Priority** | P1 (QA-5 honest refusal; Product PRD §7 principle 2 "a refusal beats a confident hallucination"; QA-6) |
| **PRD ref** | Product PRD QA-5, QA-6; Technical PRD §7.2; ADR-0011 (Accepted, Mahesh 2026-11-29, in chat: "refuse with evidence"; recorded in arxivlens-agents PR #24); ADR-0003/0018 (refusal shape) |
| **Depends on** | ADR-0011 decided (Mahesh, chat 2026-11-29; status PR #24). No open PR touches `rag.go`/`rag_test.go`/`README.md`: #131 (B-QUAL) changes only `evals/`, `scripts/eval_gate.py`, `scripts/evaluate_*.py`, `tests/test_evals_data.py`, `tests/test_evaluate_extraction.py` (checked with `git diff --name-only origin/main origin/agent/ai/B-QUAL`, 2026-11-29) |
| **Jira** | KAN-136 (one story; `labels = "task-B-ASK"`); KAN-25 (AI-5) and KAN-26 (ADR-0011) close with a pointer here |
| **Tier** | **Large, no design doc.** About 100 lines, but it adds one value (`relevance_unavailable`) to the documented `refusal_reason` set of the HTTP contract. No new field, route or type, and the shape is the ADR-0003 refusal. ADR-0011's Decision (Accepted) fixes the trigger, value, text and evidence, so it is the approved design. Review: QA, then pm-lead |
| **Size estimate** | ~110 changed lines incl. tests: `rag.go` ~+25/−5, `rag_test.go` ~+75/−2, `README.md` 1 line. If it passes 150, say so in the PR (no split) |
| **Absorbs** | AI-5 (KAN-25), plus the "Appendices" aux-section question (Mahesh, 2026-11-29: yes) |
| **Branch** | `agent/ai/B-ASK` from `origin/main` (`41956e9` or later) |
| **Status** | Ready to merge (PM APPROVE 2026-11-29 on `b604baf`; PR #136 raised) |

## Goal
During a reranker outage (the ADR-0010 fallback leaves every `RerankScore` at 0), `/v1/ask` today answers from about
20 hits nobody checked for relevance. After this bundle it refuses with evidence: it shows the passages it found,
marked unchecked, and gives no answer. A section titled "Appendices" also gets the same 0.70 bar as "Appendix A"
(today only the substring `appendix` matches, so "Appendices" slips through at 0.45).

## Scope
- `internal/query/rag.go`
  - **Relevance-unavailable refusal.** In `AskWith`, right after `HybridSearch`: if `len(hits) > 0` and **no** hit
    has `RerankScore > 0`, return:
    - `AskResponse{Answer: refusalRelevanceUnavailable, Citations: evidence, TraceID: traceID, RefusalReason: "relevance_unavailable"}`.
    - `evidence`: the hits in `poolRank` order (RRF order, as the fallback leaves them), through
      `diversify(…, DiversityWindow, PaperCap)`, cut to `maxCitations`. Each is `newCitation(i+1, h, 0, StatusUnverified)`.
    - The aux-section rule is not applied, because nothing was scored.
    - Exact text (from ADR-0011 Decision): `The relevance check is unavailable right now, so no answer is shown. The passages found are listed below, unchecked.`
    - New constants beside the ADR-0003 ones: `reasonRelevanceUnavailable = "relevance_unavailable"` and `refusalRelevanceUnavailable`.
    - Log one counts-only line in the existing `ask refused trace_id=… reason=relevance_unavailable … evidence=N` format.
      No question or passage text.
    - No `VerifyClaims`, no `Rerank` (the extractor), no LLM call, on both the quick and the full path.
  - **`filterRelevantHits`**: a hit with `RerankScore <= 0` is dropped (it never passes the 0.45 bar). Today
    `h.RerankScore > 0 && h.RerankScore < 0.45` lets 0 through.
  - **`isAuxiliarySection`**: also matches the substring `appendices`, case-insensitive, next to `appendix`.
    - Don't shorten it to `appendi`, because that would also match "Appending".
    - Update the doc comments of `filterRelevantHits`/`isAuxiliarySection`.
  - Delete the unused `EarlyRefusalThreshold`. First run `git grep -n EarlyRefusalThreshold`. If anything outside
    `rag.go` uses it, stop and note it.
- `internal/query/rag_test.go`:
  - flip `TestFilterRelevantHits/zero_rerank_score_bypasses_relevance_cutoff` (rename it to say it is dropped);
  - add the AC rows;
  - add an `AskWith` test with fakes that count embedder/LLM calls.
- `README.md` (app), the `/v1/ask` row (line 167 at `41956e9`): add `relevance_unavailable` to the list of
  `refusal_reason` values, with one clause: "the relevance check (reranker) was unavailable; `citations` are the top
  retrieved passages, `unverified`".
- Out of scope:
  - `scripts/evaluate_answers.py`: `classify` already maps an unknown reason to `error`, the ADR-0003 case-B rule.
    Adding it explicitly would mean editing `tests/test_evals_data.py`, which #131 changes.
  - `frontend/`: `SynthesisView` already shows the server text for an unknown reason.
  - `search.go` (backend).
  - The 0.45/0.70/`SupportThreshold` values; an RRF bar (Option 2, rejected).
  - `services/embedder/api.py` (the bi-encoder fallback). It is not decided; see Checklist.

## Acceptance criteria
- [x] AC1. Outage refusal, full path: `AskWith` with an LLM configured, `Quick: false`, and a fake searcher returning
      6 hits all with `RerankScore == 0` returns:
      - `RefusalReason == "relevance_unavailable"`;
      - `Answer` equal to the exact ADR-0011 text;
      - `TraceID != ""`;
      - non-nil `Citations` in `poolRank` order, capped at `maxCitations`, each with `Status == "unverified"`,
        `Supported == false`, `Score == 0`, and markers `1..K`;
      - `Claims == nil`, `AnswerKind == ""`, `PromptVersion == ""`;
      - **zero** calls on the fake embedder's `VerifyClaims` and `Rerank` and on the fake LLM.
- [x] AC2. Outage refusal, quick path: the same with `Quick: true`, and `SynthesisAvailable == false`.
- [x] AC3. Paper cap on the evidence: with 6 zero-score hits from 2 papers (4 + 2) and `maxCitations = 5`, the
      evidence is no larger than what `diversify` keeps. Assert the exact chunk IDs, so dropping the `diversify` call
      fails the test.
- [x] AC4 (amended by pm-lead 2026-11-29 from QA r1 [spec] 4: the trigger-mutant row lives in the `AskWith` tests, since the trigger is in `AskWith`). Scored pool still answers: a pool mixing ≥ 0.45 hits with 0-score hits doesn't trigger the outage
      refusal and cites only the scored ones. Table rows in `TestFilterRelevantHits`:
      - `0` → dropped;
      - `-0.1` → dropped;
      - `0.44` → dropped;
      - `0.45` → kept;
      - one row where the only scored hit is `0.45` and the rest are 0, so a mutant that changes `> 0` to `>= 0`
        in the trigger, or drops the trigger, fails a named test.
- [x] AC5. Normal refusals unchanged:
      - `TestAskRefusesWhenNothingPasses` passes **unmodified**, so all hits scored < 0.45 still give
        "No indexed papers are relevant to this question." with `citations: []` and no `refusal_reason`;
      - the ADR-0003 refusal tests pass unmodified.
- [x] AC6. "Appendices". Rows in `TestFilterRelevantHits`, each with rerank 0.6 unless stated:
      - `"Appendices"` → dropped;
      - `"APPENDICES A–C"` → dropped;
      - `"Online Appendices"` → dropped;
      - `"Appendices"` at 0.70 → kept;
      - `"Appending results"` → kept (it is not an appendix);
      - `"Appendice"` → kept (pins that the match is the whole word stem `appendices`, not a prefix).
      - The existing `Appendix A` rows stay green.
- [x] AC7. Contract: `git diff origin/main -- internal/query/server.go evals/thresholds.json` is empty, and no JSON
      tag changes in `rag.go`. `TestAskResponseShapeAndConstructor` passes unmodified. The README `/v1/ask` row
      lists `relevance_unavailable`.
- [x] AC8. `git grep -n EarlyRefusalThreshold` in the app repo prints nothing.
- [x] AC9. Coverage: `rag.go` per-file statement coverage ≥ 90%, measured with
      `go test -coverprofile=c.out ./internal/query/ && go tool cover -func=c.out | grep rag.go`. Paste the rows for
      `AskWith`, `filterRelevantHits` and `isAuxiliarySection`, and the file total. The package-wide `-cover`
      figure doesn't count.
- [x] AC10. Eval must not regress. Run `gh workflow run eval.yml --ref agent/ai/B-ASK` once on the final head and
      quote the run ID. The job log must show:
      - `GATE: PASS`;
      - every gated retrieval and answer metric in the `eval_gate.py` table at or above the latest scheduled `main`
        nightly (quote both runs' rows). Any difference must be explained by named case IDs whose candidate pool
        contains a section titled with "Appendices";
      - `refusal_reason counts` has no `relevance_unavailable` key (the reranker is healthy in CI). If it shows one,
        stop and report: the trigger is firing on a healthy reranker;
      - `ask_error_count` no higher than on that nightly.
- [x] AC11. CI on the PR head is green: `Go (vet, gofmt, test, build)`, `Python M0 unit tests`,
      `Frontend (lint, test, build)` and `Agent ownership check`. `Full stack (compose + make test-full)` also runs,
      because `internal/**` changed: quote its conclusion.
- [x] AC12. Mutation, because this is relevance gating, the same risk class as ranking. QA runs these locally and
      never pushes them. Each must fail a named test:
      - M1: trigger `> 0` → `>= 0`;
      - M2: delete the trigger;
      - M3: evidence status `unverified` → `unsupported`;
      - M4: drop `diversify` from the evidence;
      - M5: `filterRelevantHits` back to `> 0 &&`;
      - M6: drop the `appendices` clause;
      - M7: the `appendices` match → `appendi`.
- [x] Docs (PR part; the PRD part is on the Checklist):
      - README `/v1/ask` row (AC7).
      - pm-lead, after merge, in the next PRD docs PR:
        - Technical PRD §7.2 (`docs/PRD-Technical.md:285-286, :319`) gets the outage refusal and "appendix/appendices".
        - Product PRD QA-5 keeps ✅, now true during outages too (until this PR it fails open).

## Checklist
- [ ] (QA r2 nit, after #131 merges) Reword the stale "bi-encoder fallback" comments in `scripts/evaluate_retrieval.py:95,104,406` and `rag_test.go:1607`: `/internal/rerank` now returns 503 with no cross-encoder.
- [ ] (pm-lead, after merge) PRD docs PR: Technical §7.2 records that `/internal/rerank` has no bi-encoder fallback; QA-5 covers the outage refusal.
- [x] (decided by Mahesh 2026-11-29 17:18 IST: **yes, remove it**; done on #136 `3f71f00` + `b604baf`) Remove the bi-encoder fallback in `services/embedder/api.py`
      `/internal/rerank`, so that "no cross-encoder" means 503, which triggers the ADR-0010 fallback and therefore
      this refusal? While that fallback exists, a reranker that failed to load returns dot products > 0, and the new
      refusal never fires. If he says yes before QA, add it to this PR:
      - `/internal/rerank` returns 503 when `reranker_model is None`.
      - The `HTTPException` must not be swallowed by the `except Exception` → 500 branch at `api.py:272`.
      - Add a no-download test under `tests/` (mock the model globals).
      - That is about 30 lines.
      If he says no, or hasn't answered, leave it out and write "api.py: out of scope, ADR-0011 sub-question open" in Notes.

## Verification
```bash
cd app
go vet ./... && gofmt -l internal/query
go test ./internal/query/ -run 'TestFilterRelevantHits|TestAsk' -v
go test -coverprofile=c.out ./internal/query/ && go tool cover -func=c.out | grep rag.go
git grep -n EarlyRefusalThreshold || echo none
git diff origin/main -- internal/query/server.go evals/thresholds.json   # empty
make test-unit && make lint
gh workflow run eval.yml --ref agent/ai/B-ASK   # AC10; then read the job log
```

## Notes
- 2026-11-29 (pm-lead): **Final review: APPROVE** on `b604baf`. Eval run 46261081886 shows `GATE: PASS` with gated rows equal to nightly 46161068211 and no `relevance_unavailable`; CI 7/7; mutants 24/24; mergeable onto `main` `c2011a8`. Evidence r3-pm-13..15. PR #136 raised: ready for review, `ready-to-merge`. AC4 wording amended (QA [spec] 4).
- 2026-11-29 (pm-lead): Specced from Mahesh's chat decisions (2026-11-29, 16:30 IST):
  - ADR-0011 "Refuse with evidence";
  - "a section titled 'Appendices' counts as auxiliary".
  AI-5's extra tests are already done:
  - the "Notable results" pin is AI-14 `word containing table kept: Notable`;
  - `maxCitations <= 0 → 5` is in `AskWith`.
  So they are dropped. The AI-5 premise was re-checked on `41956e9`:
  - `filterRelevantHits` `rag.go:813` still keeps a score of 0;
  - `rerankAndSort` `search.go:224` still leaves every score at 0 on a fallback;
  - `EarlyRefusalThreshold` is at `rag.go:23`.
  Why the trigger is "no score > 0" and not a flag from `HybridSearch`: a flag would change `search.go` (backend). The
  cross-encoder's sigmoid is computed in fp32 (`api.py:99`), so a healthy reranker returning exactly 0 for *every* pool
  hit isn't a realistic case. AC10's "no `relevance_unavailable` in CI" is the check on that.
- 2026-11-29 (ai-engineer): Built on `agent/ai/B-ASK`, draft ArxivLens PR #136, head `4b696a5`.
  - 210 changed lines (193+/17−, tests 146), above the ~110 estimate. Not split, as the spec says.
  - CI green on `4b696a5`: Go, Python M0, Frontend, Agent ownership, DB, Full stack (run 46255468409).
  - Local (Go 1.24 stdlib-only scratch module with `pgx`/`db` stubs): vet/test pass; `rag.go` coverage 448/452 = 99.1%
    (`AskWith`, `filterRelevantHits`, `isAuxiliarySection` 100%); author self-check M1–M7 all killed (QA re-runs).
  - Two `TestCitationQuote` fixtures had no rerank score and relied on the old 0-bypass; they now carry 0.9 (assertions unchanged).
  - AC10 not run: the eval workflow is dispatch-only and the author was told not to dispatch it. QA/pm-lead dispatches it once on the final head.
  - api.py: out of scope, ADR-0011 sub-question open (Checklist item stays pending).
- 2026-11-29 (ai-engineer, round 1): QA nits 1–3 fixed on PR #136, head `78caccf` (tests + README only; `rag.go` unchanged from `4b696a5`, so eval run 46256581005 still applies).
  - Nit 1: `poolHit` fixtures carry `RRFScore = 1/(60+rank)`. Local scratch check: X5 (evidence score `0` → `h.RRFScore`) survives the `4b696a5` tests and is killed by `TestAskRelevanceUnavailable/quick=false|true`.
  - Nit 2: README `relevance_unavailable` has its own sentence. Nit 3: `TestAskRerankFallbackLogsResponseTraceID` asserts the reason.
  - CI 6/6 green on `78caccf`. 214 changed lines.
- 2026-11-29 (ai-engineer, round 2): ADR-0011 sub-decision (Mahesh 17:18 IST, recorded on arxivlens-agents PR #24 `9e8f161`) built on PR #136, head `b604baf`. The Checklist item is ticked.
  - `api.py`: `/internal/rerank` answers 503 without the cross-encoder model or tokenizer, raised before the `try` so the 500 branch can't swallow it. The bi-encoder path and the `numpy` import are removed. A failed cross-encoder load leaves neither global set.
  - Tests: `test_verify.py` 503 test (3 combinations) replaces the bi-encoder lock test. `test_m0.py` adds a partial-load test and checks the new log text.
  - `3f71f00` failed `Python M0`. The `mps` device-move test passed only because the old code swallowed `AttributeError` from a fake with no `half()`, leaving a half-loaded model. Fixed in the fixture (`b604baf`); assertions unchanged.
  - Callers checked: compose healthcheck already requires `"reranker":true`; M3 needs real scores; `evaluate_retrieval.py` refuses without the cross-encoder; the Go client maps a 503 to an error. Its docstring line 95 ("uses bi-encoder dots") is now stale, but #131 owns that file, so it's left alone.
  - README: the `relevance_unavailable` sentence names the 503 and says there is no bi-encoder fallback.
  - CI 6/6 green on `b604baf`. Eval dispatched once: run 46261081886 (the coordinator cancelled 46256581005). 6 files, 297 changed lines.
