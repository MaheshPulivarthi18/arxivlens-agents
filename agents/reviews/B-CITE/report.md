> Provenance: qa-reviewer's harness refused to write this file. The text below is the reviewer's report, saved verbatim by the orchestrator on 2026-11-29. Evidence: commit `a32a4f6`.

## Part c · PR #137 · Small · combined QA+PM

# QA report: B-CITE (part c) · PR #137 · round 1 · tier Small (combined QA+PM)

**Verdict:** PASS
**Reviewed commit:** `fedc539a45c23feb3d6bd7703e86ac7dff5694c3` (branch `agent/frontend/B-CITE-c`, base `41956e9`) · **Date:** 2026-11-29
**Ticket:** `agents/tasks/B-CITE.md` (part c: AC4, AC6 part c) · **PRD:** Product PRD UI-5 (BibTeX export); ADR-0025 Option 1 (Mahesh accepted it 2026-11-29 in chat; the status change is arxivlens-agents PR #25, so main still says Proposed)

Reviewed from the ticket, the ADR, the diff and CI only. I didn't use the PR description or the developer's notes as evidence.

### Test results
| Check | Source | Result |
|---|---|---|
| Frontend (lint, test, build) | CI job 141335167784 (merge `44d3dfe` = fedc539 into 41956e9) | **success**. oxlint: `Found 0 warnings and 0 errors.` (main: also 0). `Tests 271 passed (271)` (main: 266). `src/lib/bibtex.test.js (11 tests)` (main: 6). `built in 1.18s`. See `c-01` |
| Agent ownership check | CI job 141335167857 | **success**: `Ownership OK for role=frontend (99 changed lines)`. See `c-02` |
| Go / Python M0 / DB | CI | success (none of that code changed) |
| `npx vitest run src/lib/bibtex.test.js` | Not run locally: the npm registry is unreachable | CI is the pass/fail. As a logic check only, I bundled the PR's real test file with esbuild under a minimal `vitest` shim: 11/11 pass. Main's test file against the PR code: 6/6. A harness control (`join(' and ')` changed to `join(', ')`) fails 2 tests, so the shim can catch failures. See `c-03` |
| Real BibTeX parse of a `.bib` the PR generated | Local, BibTeX 0.99d | Exit 0; author counts as expected. See `c-04` |
| `make test-unit` / `make lint` | Not run locally: no Go 1.25 or npm | CI Go and Frontend jobs are green |
| `make eval` | Not run: frontend-only change | n/a |

### Acceptance criteria
| AC | Met? | Evidence |
|---|---|---|
| AC4: Ada/Alan with year 2017 gives `author = {Ada Lovelace and Alan Turing}` and `year = {2017}` | ✅ | Exact-string test at `bibtex.test.js:55-61`, green in CI (`c-01`) and the shim (`c-03`). BibTeX reads 2 names (`c-04`) |
| AC4: `&` and `_` in names are escaped | ✅ | Test at `:63-66`. In BibTeX, names with `& _ % # { } \` each stay one escaped name with balanced braces (`c-04`, entries 4 and 6) |
| AC4: `authors` absent, `[]` or not an array gives no author line | ✅ | Test at `:68-74` covers absent, null, `[]`, all-blank, a string, an object and a number. `c-04` entry 9 has no author; blank or null names inside the array are dropped (entry 7) |
| AC4: `published_year` absent, 0 or 1990 falls back to `arxivYear` | ✅ | Test at `:76-86` also covers null, `'2017'`, 2017.5 and NaN. The boundary 1991 is kept. A bad ID with year 0 gives no year line |
| AC4: year 2017 on ID 2401.01234 gives 2017 (the API wins) | ✅ | `:84` and the exact-string test |
| AC4: the header sentence appears only when some entry lacks authors | ✅ | Test at `:88-99` covers all authored, one entry missing authors, and a written answer that drops its author-less citation. The check runs on the deduped, filtered list `kept` |
| AC6 (part c): ownership and Frontend jobs green; `migrations/` and `shared/` diff empty | ✅ | `c-00` shows 5/5 success. `c-02` shows 3 files, all under `frontend/`, and a 0-line diff for `migrations/` and `shared/` |

Extra checks:
- **No test weakened.** The only removed lines in the test file are the two import lines, which were extended (`c-02`). Main's test file passes against the PR code (`c-03`).
- **Output without the new fields is unchanged except the header.** I compared main and PR on 8 citations: `bibEntry` output is byte-identical, and the `bibFile` text after the header is identical for default, quoted and synthesized exports (`c-05`).
- **The header change is in the spec.** Part c's scope gives the exact wording, and the PR uses it verbatim. ADR-0025 Consequences say to mention missing authors only when some exported entry lacks them.
- **Brace-wrapping works.** BibTeX splits author lists on "and" in any case: the unbraced controls `Barnes and Noble Lab` and `Barnes AND Noble` each become 3 names (`c-04`). The PR's `/\band\b/i` braces both, so each stays 1 author. `Anderson Brand` and `Ferdinand Sand` are not braced, and a lone `and` becomes `{and}`.

### PRD fit
UI-5 wants a BibTeX export a researcher can paste straight into a paper. Once parts a and b merge, entries carry real authors and the arXiv first-version year, as ADR-0025 Option 1 says. Before then, output is unchanged except the header wording. Nothing is invented, and every entry keeps its `url`, so the source stays one click away.

### Findings
1. [nit] No test pins `bibName`'s case-insensitive `i` flag or its word boundaries; every test uses lowercase "and". Without the flag, BibTeX would split `Barnes AND Noble` (`c-04` controlB) and no test would fail. Add rows for `'Barnes AND Noble'` (braced) and `'Anderson Brand'` (not braced). Appended to the ticket's Checklist.
2. [nit][spec] When no exported entry has authors, the header still says "Some entries have no author". That will be every export until parts a and b merge. The ticket mandates this wording, so it's for pm-lead, not the developer.
3. [spec] The ticket header says Tier Large, reviewed by QA then pm-lead. On your instruction I reviewed this part as Small (99 lines, frontend-only, no contract change). pm-lead should record the tier per part; part a stays Large.
4. [spec] The `Depends on` row requires ADR-0025 Accepted, but main still says Proposed until arxivlens-agents PR #25 merges. Part c doesn't depend on it at runtime because the fields are optional.

### Missing tests
- `bibName` with uppercase "AND" and with a name like "Anderson" (finding 1).
- `bibFile([])` gives the plain header. This is harmless because the UI disables export when the count is 0 (`ReferencesStack.jsx:149`), so no test is needed.
- Observation only: `bibEscape` doesn't escape `~` or `^`. This predates the PR, also affects titles, and is outside AC4.

### Mutation
Not applicable: this is not risky code under the rules. The `c-03` harness control is only a sanity check on the shim.

### PM checks
- **Scope:** three files, all inside part c's scope. Nothing out of scope (no UI card change, no `month`, no author cap). No new dependency, and nothing that belongs in arxivlens-agents leaked into the app repo.
- **Size:** 99 lines, under the Small limit of 150.
- **Docs:** the app README doesn't mention the export, so it needs no change. The UI-5 note is pm-lead's job after merge.
- **Contracts:** the code reads the new fields only when they are present and well-typed, as ADR-0025 tells clients to do.

### Evidence (`agents/reviews/B-CITE/evidence/`, pinned at `a32a4f6`; each image header shows app commit fedc539)
| File | Shows |
|---|---|
| `c-00-ci-checks` | 5/5 check runs succeeded on fedc539 |
| `c-01-frontend-ci-log` | Frontend job: lint 0 warnings, 271 tests, `bibtex.test.js` 11, build OK; main baseline 266 / 6 / 0 |
| `c-02-scope` | Changed files, empty `migrations/` and `shared/` diff, only import lines removed from the test file, no `bib` mention in the README, ownership OK |
| `c-03-AC4-tests-shim` | PR test file 11/11, main test file 6/6 on the PR code, harness control fails 2 |
| `c-04-AC4-real-bibtex` | BibTeX 0.99d author counts per entry, plus the unbraced controls |
| `c-05-unchanged-without-fields` | Main vs PR byte-identical without the new fields; only the header differs |

Folder: https://github.com/MaheshPulivarthi18/arxivlens-agents/tree/a32a4f6a622ee62d7f7df910d313dde495fac7be/agents/reviews/B-CITE/evidence

### Hand-off
PASS (Small, so this is the combined QA + PM verdict). PR #137 is raised: evidence table in the description, ready for review, label `ready-to-merge`. Moving Jira to Ready to merge is left to you. Nit 1 is on the ticket's Checklist; findings 2–4 are for pm-lead.
