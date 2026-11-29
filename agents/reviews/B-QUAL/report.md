# QA report — B-QUAL · PR #131 · round 1 · tier Large

> Provenance: written by qa-reviewer. The QA harness refused to write this file, so the orchestrator saved qa-reviewer's text verbatim (2026-11-28). Same content as the PR comment https://github.com/MaheshPulivarthi18/ArxivLens/pull/131#issuecomment-7234389707. Evidence: `agents/reviews/B-QUAL/evidence/` at `e1510b0`.

**Verdict:** FAIL (1 blocking finding, the rest nits)
**Reviewed commit:** `f9434b2543fef03dfb651985ad6d57fa97c8bce9` · **Date:** 2026-11-28
**Ticket:** `agents/tasks/B-QUAL.md` · **Design:** `docs/design/B-QUAL.md` (Approved, PM decision with 3 conditions) · **PRD:** Product §8 (`/v1/search` p95 < 1.5 s), ING-3; Technical §6.1, §9; ADR-0012 (Proposed)

Inputs used: the ticket, the design and its PM decision, `git diff origin/main...origin/agent/ai/B-QUAL` (merge base `5fcbd5f`), the CI check runs and the eval.yml job logs. I did not use the developer's self-report.

## Test results
| Check | Source | Result |
|---|---|---|
| Go, Python M0, Frontend, DB, Full stack, Agent ownership, eval | CI on head | all success (00-ci-checks) |
| `pytest -q -rs tests/test_evals_data.py tests/test_evaluate_extraction.py` | local worktree at `f9434b2` | 328 passed, 2 skipped. Skips: DB opt-in, and "AC1 not met: no hand labels…" (01-pytest) |
| ruff E,F,W, line length 130, on touched .py files | local | All checks passed |
| `evaluate_extraction.py` with no labels, `--help`, heuristic grep, PDFs | local | exit 2 with message; `--help` OK; grep empty; no PDF (04) |
| `make test-unit` / `make lint` | not run locally: no Go 1.25 or npm | CI green |
| `make eval` | not run locally: no Docker. CI dispatch run 46058471495 | GATE: PASS; gated metrics = nightly 46036660815 (05, 06) |

## PM conditions
| # | Condition | Met? | Evidence |
|---|---|---|---|
| 1 | Verbatim cherry-pick first, then rebase-only commit, then search commits | ✅ | Same patch-id `55ddebaa…` for `d2ad9c5` and `77adfcc`. The `c^..c` diffs differ only in one README hunk offset (`-66`→`-199`); the `+` lines are the same and `-x` is kept. The `d2ad9c5..77adfcc` diff of scorer, tests and EXTRACTION_BASELINE is 0 lines. `81c2e8a` changes only the skip reason, adds `test_missing_dataset_exits_2` and adds the labelling steps (02) |
| 2 | ≤ ~200 lines outside commit 1 | ✅ | 184 + 8 = 192 (02) |
| 3 | No gate change; AC2 test proves exit code unchanged | ⚠ | thresholds/services/Makefile diffs empty; `check_thresholds` byte-identical; no `search` key in thresholds (03). Exit-code proof missing (finding 1) |

## Acceptance criteria
| AC | Met? | Evidence |
|---|---|---|
| AC1 | ✅ | `evaluate_search.py` POSTs `{"query","limit":5,"rerank":true}`, makes one uncounted warm-up call on `queries[0]`, then times one call per query. The result goes in `results["search"]` and the summary line is printed. `test_search_measure_warmup_excluded_and_keys` and `test_search_line_printed` pass. The CI log line is quoted under AC3 (05) |
| AC2 | ❌ | Keys in `REPORT_ONLY_KEYS`; no thresholds diff; `test_search_latency_is_report_only` shows the checks list is unchanged. But `main`'s exit code is only compared on a fixture that already exits 1, and mutant M2 survives (07). See finding 1 |
| AC3 | ✅ | Run 46058471495 (head `f9434b2`, success) prints `/v1/search p50/p95 (ms): 9831 / 10092 (report-only, ADR-0012 Proposed; target 1500) errors=0/78 profile=cpu-only`. Rerank R@5 / MRR / NDCG@5 = 0.9850 / 0.9765 / 0.9707 on both this run and nightly 46036660815; citations 1.0, refusals 1.0, expected_paper_hit 1.0, near-miss 0.80, GATE: PASS on both (05, 06) |
| AC4 | ✅ | Production-call, no-copied-heuristic, scoring and politeness/cache tests (≥ 3.0 s, no PDF under `evals/`) green; grep empty; no `*.pdf` in `git status` (01, 04) |
| AC5 | ✅ (no-labels branch) | Skip reason "AC1 not met: no hand labels. …"; exit 2 "could not run: dataset … not found"; `--help` works; EXTRACTION_BASELINE has the labelling steps; no agent-written labels (01, 04) |
| AC6 | ✅ | Local 328 passed / 2 skipped; ruff clean; CI green (00, 01) |
| AC7 | ✅ | README: what is measured, why report-only, `--skip-search`, the ADR-0012 follow-up; extraction section carried; BASELINE row updated |

**Scorer with no labels:** sensible. It refuses with exit 2, writes no results, never fetches (`test_missing_dataset_exits_2` makes `PoliteFetcher.fetch` fail the test), and produces no fake baseline.

## PRD fit
The PR implements ADR-0012 Option 2 for Product PRD §8 without a gate, and gives the first real number: `/v1/search` p95 ≈ 10.1 s on CPU CI against the 1.5 s target. It also makes ING-3's detector scoreable once hand labels exist. It fits the PRD once finding 1 is fixed.

## Findings
1. **[blocking]** The AC2 exit-code proof is missing. Mutant M2 (`passed = all(c["passed"] for c in checks) and not (results.get('search') or {}).get('search_error_count')` in `eval_gate.main`) survives both suites (328 passed). `test_search_errors_never_exit_2` uses the `_gate_main` stubs, whose baseline exit is already 1 (`correct_refusal_rate` fails), so `code == skipped` compares 1 == 1. AC2 says "0 when the rest passes". Fix: stub `/v1/ask` so the answer and refusal sets pass, then assert `skipped == 0 and code == 0` for both parametrizations. The fix is accepted when it kills M2.
2. [nit] The PR body is stale: AC3 "not run yet", "CI: pending".
3. [nit] `make_http_search` doesn't catch `http.client.HTTPException` (e.g. `IncompleteRead`). One such response makes `run_search` report all 78 calls as errors and lose the timings already measured.
4. [info] Ungated Dense Vector R@5 is 0.9060 on dispatch vs 0.9188 on the nightly. The nightly is on `53171d6`, not the PR base, and retrieval is untouched, so this isn't attributed to this PR.
5. [info] On CPU the search phase adds ≈ 13 min to eval.yml (79 × ~10 s); the design estimated 1–2 min.

## Missing tests
- An exit-code test where the rest of the gate passes (finding 1).

## Mutation (only the requested check; local worktree, never pushed)
| Mutant | Result |
|---|---|
| M1: `main` appends a failing check when search p95 > 1500 | killed |
| M2: `main`'s pass decision also requires zero search errors | **survived** (07) |
| M3: `run_search` re-raises instead of returning `failed()` | killed |
| M4: `check_thresholds` fails on search errors | killed (3 tests) |

## Hand-off
FAIL → ai-engineer, rework round 1 on this PR. Fix finding 1; fix nits 2–3 here or append them to the ticket's `## Checklist`. No follow-up tickets.

## Evidence
00-ci-checks · 01-pytest · 02-commit-seams · 03-no-gate-change · 04-scorer-no-labels · 05-ac3-eval-dispatch · 06-ac3-nightly · 07-mutant-M2-survives (each `.png` + `.txt`)

---

# Round 2 — PR #131 · head `2d197c6a7a8bfa77048367754ea9bf1cbd93bf83` · 2026-11-29

**Verdict:** PASS, conditional on (a) #135 merging and (b) one eval.yml run on #131 after it picks up #135 (rebase or merge `main`) that prints the `/v1/search` line with `n=20/78 (cpu-only sample)` and ends `GATE: PASS`. pm-lead checks (b) before raising the PR. No blocking findings.

The round-2 commits are `32f1166` (the round-1 fixes) and `2d197c6` (the cpu-only 20-query sample). The branch merges cleanly with `main` `e16f40f` (`git merge-tree`).

## Test results
| Check | Source | Result |
|---|---|---|
| Go, Python M0, Frontend, DB, Full stack, Agent ownership | CI on `2d197c6` | success (10) |
| eval | CI, dispatch run 46234491265 on `2d197c6` | **failure: `##[error]The action 'make eval' has timed out after 45 minutes.`** The step ran from 07:28:26 to 08:13:38. Retrieval finished at 07:46:34 (18 min) with Hybrid RRF + Rerank 0.9850 / 0.9765 / 0.9707, the same as the nightly. Answers finished at 08:12:49 (26 min): supported citations 100% (64), answers citing expected 100% of 22, correct refusals 100% of 22. The search phase had about 49 s left and never printed its line (14) |
| `pytest -q -rs tests/test_evals_data.py tests/test_evaluate_extraction.py` | local worktree at `2d197c6` | 332 passed, 2 skipped (the DB opt-in skip and "AC1 not met: no hand labels") (11) |
| ruff E,F,W (line length 130) on touched .py files | local | All checks passed |

**Is the timeout #131's fault?** No. On `main`'s own nightly 46161068211 the `make eval` step took **44m06s** of its 45 min (22). The round-2 change cuts the search phase from 79 calls to 21 on CPU (the warm-up plus 20). The run timed out before the search phase started printing, at 44m23s after retrieval and answers. With #135's 75-min step budget there is room for the ~4–5 min the sample needs.

## Round-1 findings re-checked
| # | Round 1 | Now |
|---|---|---|
| 1 [blocking] | Mutant M2 (search errors fail the run) survived | **Fixed.** The new `_passing_gate` stubs answer the answer set and refuse the refusal set. `test_search_errors_never_exit_2` now asserts `skipped == 0 and code == 0`, and the new `test_search_samples_first_20_on_cpu_only_and_stays_report_only[cpu/mps/cuda]` asserts `main(...) == skipped == 0`. Local mutants, never pushed (12): M1 (p95 > 1500 check in `main`) killed by 1 test; **M2 killed by 5 tests**; M3 (`run_search` re-raises) killed by 1; M4 (check inside `check_thresholds`) killed by 6. The worktree was clean after reverting |
| 2 [nit] | PR body stale on AC3 | The body still needs refreshing for round 2 (AC3 has no passing run on this head). pm-lead rewrites it when raising |
| 3 [nit] | `http.client.HTTPException` not caught | **Fixed** (added to the except tuple). `test_http_search_counts_a_broken_response_as_one_error` checks that one `IncompleteRead` counts as one error and the other timings are kept |
| 4, 5 [info] | Dense baseline drift; search phase ~13 min on CPU | 4 unchanged (not this PR). 5 is addressed by the cpu-only sample |

**No gate change (condition 3):** the `thresholds.json` / `services/` / `Makefile` diff is 0 lines, and the `check_thresholds` body diff vs `5fcbd5f` is 0 lines (13).

## The cpu-only 20-query sample
- **What it does:** `evaluate_search.sample()` keeps the first `CPU_SAMPLE = 20` queries when the hardware profile is `cpu-only` (`eval_gate.CPU_PROFILE`), and all 78 otherwise, including when the profile is unknown. The block records `search_total` (78) and `search_sample` (`"cpu-only sample"` or `null`). The line prints `n=20/78 (cpu-only sample) errors=N/20`. The test covers cpu → 20, mps/cuda → 78, the warm-up-then-prefix call order, and exit 0 for each. It's deterministic and it says so in the output. Because the numbers are report-only and the target is GPU-profile, a sample on CPU is reasonable.
- **[nit] The sample is biased.** The first 20 `retrieval.jsonl` rows are all `abstract-paraphrase`; the file has 34 abstract-paraphrase, 24 body-detail, 8 siblings, 6 own-words and 6 multi. `queries[::4]` also gives 20 queries, deterministic, and covers all five kinds (9 / 6 / 2 / 1 / 2) (13). This is recommended, not blocking: rerank cost depends mostly on the candidate pool, not the kind, and nothing is gated.
- **[spec] Suggested AC1 rewording for pm-lead:** "`make eval` times `POST /v1/search` (`rerank: true`) after one uncounted warm-up call: once per `evals/retrieval.jsonl` query, or, on the `cpu-only` profile, once per query in a fixed, deterministic sample of 20 (recorded as `search_total` and `search_sample`). The results JSON gets `search_p50_ms`, `search_p95_ms`, `search_count`, `search_error_count`, `search_total` and `search_sample` next to `hardware`, and the summary prints `/v1/search p50/p95 (ms): a / b (report-only, ADR-0012 Proposed; target 1500) n=<count>/<total>[ (cpu-only sample)] errors=N/<count> profile=<p>`."

## Size (condition 2: ~200 cap)
Outside commit 1 the PR now has 257 insertions + 8 deletions = **265 lines**: code 116 (`eval_gate.py` +31/−4, `evaluate_search.py` +81), tests 131 (`test_evals_data.py` +114/−1, `test_evaluate_extraction.py` +14/−2), docs 18 (13). The overage comes from the round-1 rework (tests for the blocking finding and the nit) and the sample with its test, not from new scope. Each commit does one thing (`32f1166` QA fixes, `2d197c6` sample). **Judgement: still followable commit by commit.** pm-lead should record the waiver in the design's PM decision.

## AC status at `2d197c6`
AC1 ✅ in code and tests, with the wording change above. AC2 ✅ (M2 killed). **AC3 ⚠ unverified on this head**: the round-1 run 46058471495 on `f9434b2` printed the line, but the current code's line (`n=20/78 …`) has not appeared in CI because of the timeout. That is condition (b). AC4–AC7 are unchanged from round 1 and green locally (11). The README is updated for the sample.

## PM-equivalent check (product fit)
The PR still delivers ADR-0012 Option 2 without a gate. A deterministic CPU sample is a fair trade for CI time, because CPU latency is informational (Technical PRD §9) and the 1.5 s target belongs to the reference GPU profile, which times all 78. The output labels the sample (`n=20/78 (cpu-only sample)`), so nobody will mistake it for a full run. The scorer's honest refusal without labels is unchanged. No scope creep, and only ai-engineer paths were touched.

## Hand-off
PASS (conditional) → pm-lead. Before raising: confirm #135 merged, then one eval.yml run on #131 (after picking up `main`) showing the `n=20/78 (cpu-only sample)` line and `GATE: PASS`. Then reword AC1, refresh the PR body and record the size waiver. Nits (stride sample) are fixed here or appended to the ticket's `## Checklist`.

Evidence (round 2): 10-r2-ci-checks · 11-r2-pytest · 12-r2-mutants-killed · 13-r2-size-gate-sample · 14-r2-eval-timeout

---

# #135 (B-QUAL-ci) — combined QA + PM-equivalent · Small · head `765a290ff16922e31155e82ddc38663a5d7226c4` · 2026-11-29

**Verdict: PENDING.** Every static check passes, but the PR's own Eval check (run 46241781978) is still `in_progress`. At 08:21 UTC it was on "Build Go CLI, make stack-up, migrate", and `make eval` had not started, so no `make eval` duration exists yet (21). Under the QA rules a running CI check means PENDING, not PASS, so I have **not** marked the PR ready and have **not** added `ready-to-merge`. Re-review when the run finishes: PASS if it is green and its `make eval` step stays under 75 min.

| Check | Result |
|---|---|
| Scope | Correct. Two files (`.github/workflows/eval.yml`, `CONTRIBUTING.md`), +9/−7, backend-owned; ownership check success. Tracked on B-QUAL's checklist, not a new ticket |
| Budget sum | Correct. 10 + 44 + 1 + 70 + 75 + 2 = **202** → job timeout 210 (≤ 360). The same method as the OPS-H20 comment it replaces (old sum 172 → 180). 44 × 1.7 = 74.8 → 75 (20) |
| No gate or threshold touched | Correct. The `evals/` + `scripts/` diff is 0 lines. Only `timeout-minutes` (step 45→75, job 180→210) and comments changed. Every other step timeout is unchanged (seed 70, prefetch 45, stack-up 32…). The seed step's `budget=70` warning is untouched. No `continue-on-error` added (20) |
| Comments accurate | Yes. The `make eval` step durations I measured (22): nightlies 22m31s, 23m08s, 28m26s, 33m10s, 39m21s ("22–39 min" ✓); nightly 46161068211 on `213416b` 44m06s ("44 of 45" ✓). On that nightly retrieval ended 17m57s after the step started (~18 ✓), with rerank avg 13668 ms/query ("~13.8 s" is 13.7 rounded up; fine). Answers took the remaining ~26 min ✓ |
| actionlint | The "Lint the harness (actionlint, compose config)" step passed in run 46241781978 (21) |
| Other CI | Go, Python M0, Frontend, DB, Agent ownership: success (21) |
| CONTRIBUTING row | Matches the YAML (70 / 75 / 210) |

**PM-equivalent check:** this is a CI time budget, not a quality gate. CPU latency is informational per Technical PRD §9, so a longer step budget doesn't weaken any gate. It unblocks B-QUAL's AC3 without new scope.
[nit] The step comment cites B-QUAL's search sample, which is not on `main` until #131 merges. That's acceptable as the stated reason for the headroom.

Evidence (#135): 20-pr135-diff-budget · 21-pr135-ci · 22-pr135-eval-durations

## #135 round 2: PENDING → PASS (Small tier, combined QA + PM) · 2026-11-29

The pending condition is met. On head `765a290`, eval run 46241781978 concluded **success**:
- `make eval` ran 09:04:19 → 09:48:32Z = **44m13s**, within the new 75-min step budget.
- `make eval-seed` took 42m10s.
- The gate printed `GATE: PASS`: Recall@5 0.9850 ≥ 0.8; citation 1.0; refusal 1.0; ask_errors 0 (23).

The six normal checks are green (21).

**Verdict: PASS.** Raised under the Small tier (combined verdict, QA raises the PR):
- marked ready for review;
- `ready-to-merge` label added;
- PR comment posted.

**Merge order:** #135 before #131. After #135 merges, #131 picks up `main` and eval is re-dispatched to satisfy #131's condition (b).

Evidence (#135 r2): 23-pr135-eval-pass (rendered from the live run via `agents/tools/render_evidence.py`).

---

# PM review (B-QUAL) · PR #131 · head `141699860c345f03f21f69cc8f057a86d438dbd7` · 2026-11-29

**Verdict: APPROVE.** Both QA round-2 conditions are met:
- (a) #135 merged as `41956e9`;
- (b) eval run 46254022956 on `1416998` (the head after `main` was merged in) succeeded. Its `make eval` step ran 11:26:11 → 11:52:48Z (26m37s of 75), printed `/v1/search p50/p95 (ms): 7729 / 8611 (report-only, ADR-0012 Proposed; target 1500) n=20/78 (cpu-only sample) errors=0/20 profile=cpu-only`, and ended `GATE: PASS` (24, 26).

All 7 checks on `1416998` are success (25). I opened every evidence file 00–26. 24 and 25 are new in this review, rendered with `render_evidence.py` from `gh api` and `gh run view 46254022956 --log`. 26 is the full summary table, whose PNG is cut at 60 lines; 24 shows the result lines.

## Acceptance criteria (final)
| AC | Met? | Evidence |
|---|---|---|
| AC1 (reworded, below) | ✅ | One uncounted warm-up, then the `[::4]` stride sample of 20 on cpu-only (`b9ad9da`; 13 shows the kinds 9/6/1/2/2). The keys and the line are printed in CI (24) |
| AC2 | ✅ | Report-only keys, no thresholds diff (25: the thresholds/services/Makefile diff is empty). Exit code 0 == 0 on a passing baseline; M2 killed by 5 tests, and M1/M3/M4 killed too (12) |
| AC3 | ✅ | Run 46254022956: the search line and `GATE: PASS` (24). Rerank R@5/MRR/NDCG@5 = 0.9850 / 0.9765 / 0.9707, identical to the nightly and to the round-1 run (26, 05, 06). Citations 1.0, refusals 1.0, ask_errors 0 |
| AC4 | ✅ | The production `_parse_doc_sections` call, no copied heuristic, scoring and politeness tests (01, 04, 11) |
| AC5 | ✅ (no-labels branch, by Mahesh's decision) | Skip "AC1 not met: no hand labels…"; exit 2; `--help` works; labelling steps in `EXTRACTION_BASELINE.md`; no agent-written labels (04, 11) |
| AC6 | ✅ | 332 passed, 2 skipped locally (11). CI: Python M0, Go and Agent ownership check all success (25) |
| AC7 | ✅ | `evals/README.md` covers the search latency (with the sample) and the extraction section |

**AC1 reworded** (QA's [spec] proposal, adjusted to the stride now in the code): "`make eval` times `POST /v1/search` (`rerank: true`) after one uncounted warm-up call: once per `evals/retrieval.jsonl` query, or, on the `cpu-only` profile, once per query of a fixed, deterministic stride sample of 20 (`[::ceil(n/20)]`, recorded as `search_total`/`search_sample`). The results JSON gets `search_p50_ms`, `search_p95_ms`, `search_count`, `search_error_count`, `search_total` and `search_sample`; the summary prints `/v1/search p50/p95 (ms): a / b (report-only, ADR-0012 Proposed; target 1500) n=<count>/<total>[ (cpu-only sample)] errors=N/<count> profile=<p>`." That is written into the ticket.

## Decisions
- **Size waiver (design condition 2).** The PR is 1,023 changed lines (+1017/−6, 8 files) (25):
  - 754 are the carried, verbatim `77adfcc` (= `d2ad9c5`, reviewed in ING-8);
  - **269 are this PR's own.** The developer counted 273 against the older base.
  - The design cap was ~200 own lines with "stop and split". **Waived.** The overage is QA round-1 rework (the AC2 proof, `HTTPException`) and the CPU sample that the eval step timeout forced, not new scope. Each commit does one thing, and QA judged the PR followable commit by commit. A split now would only add a review round.
- **ING-8: merge without a baseline** (Mahesh, 2026-11-29, 16:30 IST, in chat). AC5's no-labels branch is the accepted outcome. The hand-labelled baseline comes later, when Mahesh asks for it. It isn't ticketed now.
- **ADR-0012** is still Proposed. Nothing in this PR gates on it: the numbers are report-only, and `thresholds.json` is untouched.

## PRD fit
- Product PRD §8 `/v1/search` p95 < 1.5 s is now measured on every eval. On the cpu-only CI runner it is 8.6 s (sample of 20), against a target that belongs to the GPU reference profile (Technical PRD §9; GPU profiles time all 78). The output labels the sample, so nobody can mistake it for a full run.
- ING-3's detector is now scoreable once labels exist.
- No user-facing change, so the app README is untouched. The developer docs are `evals/README.md` and `BASELINE.md`.
- pm-lead follow-up (no ticket): the next PRD docs PR notes §8 "`/v1/search` p95: measured, report-only (B-QUAL)" and the extraction scorer under ING-3.

## Checklist
Both items on the ticket are closed: AC1 is reworded above, and the size is waived above.

## Raise
After this report, the ticket and the board are committed here:
1. PR #131's body is rewritten with the per-AC evidence table, linking this repo's evidence at a pinned commit;
2. the PR is marked ready for review;
3. the `ready-to-merge` label is added.

Merge order: no dependency is left (#135 is merged).

Evidence (PM): 24-r3-eval-pass · 25-r3-ci-size · 26-r3-eval-full-table
