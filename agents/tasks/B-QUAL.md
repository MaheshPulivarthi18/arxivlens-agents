# B-QUAL: The eval reports `/v1/search` latency, and section extraction gets a scorer

| | |
|---|---|
| **Owner** | ai-engineer (code PR). The docs part is pm-lead's, already raised as arxivlens-agents PR #22 (`docs/prd-catchup`) |
| **Priority** | P1 |
| **PRD ref** | Product PRD §8 (`/v1/search` p95 < 1.5 s, not measured today), ING-3 (✅, quality never measured); Technical PRD §6.1, §9, §10; ADR-0012 (Proposed) |
| **Depends on** | Nothing open. `agent/ai/ING-8` `d2ad9c5` holds the scorer (not merged, behind `main`). For CI to run the scorer tests, B-PIPE's `Makefile` line (wildcard, so the two bundles merge in any order) |
| **Jira** | one story for the bundle under epic KAN-2 "Retrieval & answer quality gates" (`labels = "task-B-QUAL"`); KAN-12 and KAN-32 are closed and point here |
| **Tier** | Large. Before code, a short `docs/design/B-QUAL.md` (template; one page): where the search timing runs (`evaluate_answers.py`, `eval_gate.py` or a new `scripts/evaluate_search.py`), the results-JSON keys, how the ING-8 commit is brought onto `main` and what #40/#42 changed under it. pm-lead approves it |
| **Size estimate** | ~900 changed lines: ~150 new (EVAL-2 part) + ~750 carried over from `d2ad9c5` (scorer 364, tests 315, docs 75), which is written and self-contained. One PR; the two parts are separate files, so a reviewer can follow them |
| **Absorbs** | EVAL-2 (KAN-12), ING-8 (KAN-32). AI-5 (KAN-25) stays Blocked on ADR-0011 (KAN-26) and is on the decisions list |
| **Branch** | `agent/ai/B-QUAL` (start from `origin/main`, then bring `d2ad9c5` over by cherry-pick or rebase; don't reuse `agent/ai/ING-8`) |
| **Status** | Ready to merge (PM APPROVE 2026-11-29 on `1416998`; PR #131 raised) |

## Goal
(1) Every eval run shows how fast `/v1/search` is against the PRD's 1.5 s target, without changing a gate before
Mahesh decides ADR-0012. (2) The production section detector gets a reproducible scorer, so its quality can be
measured as soon as hand labels exist.

## Why report-only (ADR-0012)
ADR-0012 is Proposed. Its Option 2, which pm-lead recommends, is "measure and report now, gate later, **no threshold key yet**". Options 1 and 3
add the key `search_p95_latency_ms_max`, and AGENTS.md §2 allows that only through an Accepted ADR. So this bundle builds only the part that changes no
gate. The p50/p95 and the error count are **report-only**, `evals/thresholds.json` is untouched, and no new check can fail the run. Search
errors are reported, not gated, because Option 2's "failed calls fail the run" would also be a new failing check. If Mahesh accepts an
option, the follow-up is a few lines in `eval_gate.py` plus the key, done as a rework item on whatever is open, not a new ticket.

## Scope
- EVAL-2 part: `scripts/eval_gate.py` (plus either `scripts/evaluate_answers.py` or a new `scripts/evaluate_search.py`, which the design picks), `tests/test_evals_data.py`
  (it is in `make test-py-light`, so CI runs it), `evals/README.md`, and an `evals/BASELINE.md` note.
- ING-8 part: `scripts/evaluate_extraction.py`, `tests/test_evaluate_extraction.py`, `evals/README.md` (extraction section), `evals/EXTRACTION_BASELINE.md`,
  and `evals/extraction.jsonl` **only if** hand labels are provided (see Notes).
- Out of scope: `evals/thresholds.json`; any gate or exit-code change; `services/processor/` (backend: the detector, and a pure
  `parse_doc_sections` seam); the `Makefile` (B-PIPE carries the line); `rag.go`; AI-5.

## Acceptance criteria
- [x] AC1 (EVAL-2, reworded by pm-lead 2026-11-29 from QA r2 [spec]): `make eval` times `POST /v1/search` (`rerank: true`)
  after one uncounted warm-up call. It times every `evals/retrieval.jsonl` query, or on the `cpu-only` profile a
  fixed, deterministic stride sample of 20 (`[::ceil(n/20)]`, recorded as `search_total`/`search_sample`). The results
  JSON gets `search_p50_ms`, `search_p95_ms`, `search_count`, `search_error_count`, `search_total` and `search_sample`.
  The summary prints `/v1/search p50/p95 (ms): a / b (report-only, ADR-0012 Proposed; target 1500)
  n=<count>/<total>[ (cpu-only sample)] errors=N/<count> profile=<p>`.
- [x] AC2 (EVAL-2): No gate change. The new keys are in `REPORT_ONLY_KEYS`. `git diff origin/main -- evals/thresholds.json` is empty. A unit test with fixed numbers shows that
  `search_p95_ms = 5000` and `search_error_count = 2` leave the exit code exactly as it would be without them (0 when the rest passes), and that
  the warm-up call is excluded from the percentile.
- [x] AC3 (EVAL-2): One `workflow_dispatch` run of `eval.yml` on the branch prints the AC1 line in the job log (quote the run ID and the line), or "not run: <reason>"
  plus the command. The retrieval and answer metrics on that run match the latest nightly (no regression; this PR doesn't touch retrieval).
- [x] AC4 (ING-8): The scorer is on `main`'s parser. After the cherry-pick, the scorer still calls the production
  `services.processor.worker.ProcessorWorker._parse_doc_sections` (test with a monkeypatched module). It copies no heuristic
  (`grep -n "heading_threshold\|1.15" scripts/evaluate_extraction.py` is empty). ING-8's AC2 scoring tests and AC4 politeness/cache tests are green
  (≥ 3 s between requests, PDFs only under `.cache/`, none under `evals/`, no `*.pdf` in `git status`).
- [x] AC5 (ING-8): Dataset. If `evals/extraction.jsonl` with ≥ 10 hand-labelled rows is provided, the dataset test enforces the schema (≥ 3 layouts, pinned
  `^v\d+$` version, CC BY / CC BY-SA / CC0 licence, unique IDs, ≥ 1 heading) and the baseline (micro and per-paper P/R/F1, commit SHA, row
  count) goes in `evals/EXTRACTION_BASELINE.md`. Otherwise the dataset test **skips** with the explicit reason "AC1 not met: no hand labels",
  `--help` works, the script exits 2 "could not run: dataset … not found", and the baseline file says how to label and run. **No labels written by an agent from memory.**
  *Decided (Mahesh, 2026-11-29, 16:30 IST, in chat): merge the scorer **without** a hand-labelled baseline; the baseline comes later. So the "Otherwise" branch is the accepted outcome for this PR, and labels plus the baseline are not part of B-QUAL.*
- [x] AC6: `python3 -m pytest -q tests/test_evaluate_extraction.py tests/test_evals_data.py` is green, with output pasted. In CI the extraction tests run once B-PIPE's
  wildcard line is on `main`; before that, QA's local run of that command on the PR head is the evidence. CI `Python` light/ML, `Go`, and `Agent
  ownership check` (only `scripts/`, `evals/`, `tests/`) are green. Ruff (E,F,W, line length 130) is clean on added lines.
- [x] AC7: Docs. `evals/README.md` gets the search-latency lines (what is measured, why it's report-only, the follow-up when ADR-0012 is decided) and the extraction
  section (how to run, the scoring rules, the licence rule, how to add labels).

## Verification
```bash
cd app
make test-unit && make lint
python3 -m pytest -q tests/test_evals_data.py tests/test_evaluate_extraction.py
python3 scripts/eval_gate.py --help && python3 scripts/evaluate_extraction.py --help
git diff origin/main -- evals/thresholds.json services/    # empty
gh workflow run eval.yml --ref agent/ai/B-QUAL             # AC3, then read the job log
# No mutation testing: measurement/report code, not delivery, verification, ranking or auth.
```

## Checklist
- [x] (pm-lead) AC1 says "once per `retrieval.jsonl` query"; since `2d197c6` the cpu-only profile times the first 20 (eval.yml step timeout; coordinator 2026-11-29). GPU profiles still time all 78. Reword AC1 or reject. **Done 2026-11-29: AC1 reworded (stride sample).**
- [x] (pm-lead) Code outside the carried commit is now 265 changed lines (cap ~200 in the PM decision); the growth is QA r1 rework + the cpu-only sample. **Waived 2026-11-29: 754 carried + 269 own = 1,023 (PM review).**
- [x] (backend, harness) `make eval` step timeout 45 -> 75 min, eval job 180 -> 210 min (main nightly 46161068211 used 44/45 min; #131's cpu-only search sample pushes it over). Draft PR ArxivLens #135 (`agent/backend/B-QUAL-ci`, head `765a290`). Must merge before #131's eval run can pass; then re-dispatch eval on #131.

## Notes
- 2026-11-29 (pm-lead): **Final review: APPROVE** on `1416998`. Eval run 46254022956 printed the search line `n=20/78 (cpu-only sample)` and `GATE: PASS`; all 7 checks are green. AC1 is reworded and the size is waived (754 carried + 269 own); ING-8 merges without a baseline (Mahesh). Evidence 24–26. PR #131 is raised: ready for review, `ready-to-merge`. See `agents/reviews/B-QUAL/report.md` › PM review.
- 2026-11-29 (pm-lead): **ING-8 decided.** Mahesh (2026-11-29, 16:30 IST, in chat): "merge B-QUAL's section-extraction scorer without a hand-labelled baseline; the baseline comes later." AC5's no-labels branch is the target: the dataset test skips with "AC1 not met: no hand labels", and the script exits 2. No AC changes. The hand-labelled baseline is later work and isn't ticketed until Mahesh asks for it. The B-QUAL row on the board is unchanged.
- 2026-11-29 (ai-engineer): QA r2 nits on #131, head `b9ad9da` (+17/−9; 273 changed lines outside the carried commit). The cpu-only sample is now a deterministic `retrieval.jsonl[::4]` (20 queries, all five kinds); the line still prints `n=20/78 (cpu-only sample)`. The test asserts the exact stride and kind coverage; a local first-20 mutant fails it. The PR body is refreshed for rounds 1–2 with QA's proposed AC1 wording. Eval is not re-run: it waits for #135 to merge.
- 2026-11-29 (ai-engineer): eval run 46110330465 on `32f1166` hit the 45-min `make eval` step timeout (search ~13 min on cpu-only). `2d197c6` (+61/−15): cpu-only times the first 20 queries + warm-up, `search_total`/`search_sample` recorded, line prints `n=20/78 (cpu-only sample)`; new cpu/mps/cuda test asserts exit 0 == `--skip-search`. Local mutants killed: M2 (5 tests fail), sample-off, sample-tail. 332 passed, 2 skipped. Eval re-dispatched: run 46234491265.
- 2026-11-28 (ai-engineer): QA r1 rework on #131, head `32f1166` (+33/−6; 219 changed lines outside the carried commit). AC2 exit-code test now on a passing baseline, asserts 0 == 0; local mutant M2 killed (not pushed). `http.client.HTTPException` counted per call + test. PR body refreshed (AC3 run 46058471495: 9831/10092 ms cpu-only, GATE PASS). Item 4 → Checklist.
- 2026-11-28 (ai-engineer): built as draft PR ArxivLens #131 (head `f9434b2`). Commits: (1) `77adfcc` verbatim `cherry-pick -x d2ad9c5` +754, (2) `81c2e8a` rebase edits +18/−2, (3) `972a90f` search timing +155/−5, (4) `f9434b2` docs +11/−1; 192 changed lines outside (1). Local: 328 passed, 2 skipped (`tests/test_evals_data.py`, `tests/test_evaluate_extraction.py`); ruff clean; ownership OK (942-line warning, waived by PM). AC3: eval.yml dispatched, run 46058471495 (QA quotes the line). No hand labels (still Mahesh's decision).
- 2026-11-28 (pm-lead): design approved as ONE PR (the cap is waived for the carried scorer), with 3 conditions (`docs/design/B-QUAL.md` › PM decision).
- 2026-11-28 (pm-lead): bundle created in the process reset. **Docs part (done by pm-lead, PR #22)**: Technical PRD §7.1 (RRF pool → rerank →
  fusion FusionK=10 → top-5 ≤ 2 per paper), §7.2 (two stages, LLM only with `LLM_MODEL` and not quick, quoted answers, quote/NLI verification,
  ADR-0003 refusals), §11 roadmap, §12; Product PRD ING-6 ✅ (QA-4/QA-8 were already ✅); new ADR-0022 (quote/NLI verification), 0023 (quoted
  answers), 0024 (opt-in LLM, local Ollama, qwen2.5:3b-instruct), recorded as Accepted from Mahesh's #44/#46; ADR-0015 Superseded by §9.
- ING-8 hand labels were a **decision for Mahesh** (decided 2026-11-29, see the newest Notes entry): label about 10 CC-licensed corpus papers (he inspected 77 PDFs by hand for #42), or name someone, or accept
  merging the scorer without a baseline. Agents in this sandbox can't reach arxiv.org.
- AI-5 remains `Blocked (needs ADR-0011)`. Since #119 the relevance cutoff runs over the whole pool, so during a reranker outage `/v1/ask` answers
  from about 20 unchecked hits (citation verification still runs). It is on the decisions list.
- 2026-11-29 (qa-reviewer): #135 eval run 46241781978 green: `make eval` took 44m13s of the 75-min budget, `GATE: PASS`. Small tier PASS; PR raised (ready, `ready-to-merge`). Next: Mahesh merges #135 → merge `main` into #131 → dispatch eval on #131.
