# B-CITE: Citations carry authors and the published year, so the `.bib` export has authors

| | |
|---|---|
| **Owner** | backend-engineer (part a), ai-engineer (part b), frontend-engineer (part c). One bundle, **three PRs**: the app's `Agent ownership check` (`.github/scripts/ownership-check.sh`) allows only one role's paths per `agent/<role>/*` branch, so a single cross-area PR would fail CI |
| **Priority** | P2 (UI-5 export completeness; Mahesh asked for it 2026-11-29) |
| **PRD ref** | Product PRD UI-5 (BibTeX export); ADR-0025 (Proposed); HTTP API contract (AGENTS.md §2) |
| **Depends on** | **ADR-0025 Accepted** (the shape). Part b: part a merged and B-ASK merged (both edit `rag.go`/`rag_test.go`; B-ASK also edits README line 167). Part c: nothing beyond the ADR (the fields are optional, so it works against fixtures and merges in any order) |
| **Jira** | `KAN-n` (one story for the bundle; `labels = "task-B-CITE"`) |
| **Tier** | Large (HTTP contract addition). ADR-0025, once Accepted, is the approved design, so there's no separate design doc. Review per PR: QA, then pm-lead |
| **Size estimate** | ~210 changed lines incl. tests: a ~90 (`search.go` ~25, `search_provenance_integration_test.go` ~40, `search_test.go` ~15, README 2 rows), b ~40 (`rag.go` ~10, `rag_test.go` ~30), c ~80 (`bibtex.js` ~20, `bibtex.test.js` ~50, fixtures ~10) |
| **Absorbs** | The "Citation authors/year (new scope)" decision row (board, 2026-11-29) |
| **Branches** | `agent/backend/B-CITE`, `agent/ai/B-CITE`, `agent/frontend/B-CITE` |
| **Status** | In Progress: ADR-0025 Accepted (PR #25). **Part c merged** (#137, `dde2549`, 2026-11-29). Part a (backend) starts after B-ASK #136 merges (README overlap); part b after a |

## Goal
The `.bib` file the answer page exports (B-UI, #132) has no `author` field today ("ArxivLens does not return authors
yet"). The data is already in `papers.authors`/`papers.published_at`. Return it on every citation and search hit, and
write it into the BibTeX entries.

## Scope (shape from ADR-0025 Option 1; re-spec if Mahesh picks another)
- **Part a (backend).**
  - `internal/query/search.go`:
    - `hybridSearchSQL` also selects `p.authors` and `EXTRACT(YEAR FROM p.published_at AT TIME ZONE 'UTC')::int`
      (NULL stays NULL);
    - `SearchHit` gets `Authors []string \`json:"authors,omitempty"\`` and
      `PublishedYear int \`json:"published_year,omitempty"\``;
    - the scan maps a NULL or empty array to nil, and a NULL year or a year < 1991 to 0, so both are omitted.
      Crawler zero-time rows are stored as `0001-01-01`.
  - Tests: `internal/query/search_provenance_integration_test.go` (or a sibling under `-tags integration`, which
    runs in `db.yml`) and `search_test.go` for the JSON omission.
  - `README.md` API table: add `authors?, published_year?` to the `/v1/search` `hits` (line 166) and `/v1/ask`
    `citations` (line 167) rows, with one sentence: "paper metadata from arXiv; omitted when unknown".
  - No change to `server.go`, `vectorHitsSQL` or migrations.
- **Part b (ai).** `internal/query/rag.go`:
  - `Citation` gets the same two fields and tags;
  - `newCitation` copies them, with `slices.Clone` for `Authors` so a citation never aliases the hit (the same rule as
    `Page`);
  - evidence citations on refusals (ADR-0003, ADR-0011) carry them too.
  - `rag_test.go`.
- **Part c (frontend).** `frontend/src/lib/bibtex.js`:
  - `author = {A and B and C}`, each name `bibEscape`d, written only when `authors` is a non-empty array;
  - `year` from `published_year` when it is an integer ≥ 1991, else `arxivYear(id)` as today;
  - `BIB_HEADER`: keep the "Author fields are not included…" sentence only when at least one exported entry has no
    authors, and reword it to "Some entries have no author: ArxivLens had no author data for them".
  - Also its tests and `src/test/fixtures.js`. The README only if it describes the export (check with `git grep -n
    "bib" README.md`).
- Out of scope: showing authors in the UI cards (a product change, so ask Mahesh first); `month`/full dates
  (ADR-0025 Option 3); backfilling rows with NULL authors; capping long author lists.

## Acceptance criteria
- [ ] AC1 (a). On real Postgres (`db.yml`, `DB (migrate twice, HNSW plan + recall)`), a paper with
      `authors = {'Ada Lovelace','Alan Turing'}` and `published_at = '2017-06-12'` gives hits with those authors in
      that order and `published_year == 2017`. A paper with NULL authors and `published_at = '0001-01-01'` gives
      `Authors == nil` and `PublishedYear == 0`. Quote the test names from the job log.
- [ ] AC2 (a). JSON: a `SearchHit` with no authors/year marshals with **no** `authors` and `published_year` keys
      (not `null`, not `0`, not `[]`). Ranking is unchanged: `git diff origin/main -- internal/query/search.go`
      touches only the select list, the struct and the scan, and the existing search/rerank tests pass unmodified.
- [ ] AC3 (b). `newCitation` copies both fields. Mutating `hit.Authors[0]` after the call doesn't change the
      citation. A refusal's evidence citations carry them. Absent values are omitted in the `/v1/ask` JSON.
      `TestAskResponseShapeAndConstructor` is extended, not loosened.
- [ ] AC4 (c). `bibEntry` produces the following:
      - with `authors: ['Ada Lovelace', 'Alan Turing']` and `published_year: 2017`:
        `author = {Ada Lovelace and Alan Turing}` and `year = {2017}`;
      - with a name containing `&` or `_`: that character is escaped;
      - with `authors` absent, `[]` or a non-array: no `author` line;
      - with `published_year` absent, `0` or `1990`: the `arxivYear` fallback;
      - for `published_year: 2017` on ID `2401.01234`: `2017` (the API wins).
      The header sentence appears only when some entry lacks authors.
- [ ] AC5. Eval (after part a merges, on the next nightly or a dispatched `eval.yml` run): `GATE: PASS`, retrieval
      metrics equal to the previous nightly, and the `/v1/search p50/p95` line (B-QUAL, report-only) quoted before and
      after. A p95 rise of more than 10% is reported to pm-lead, not hidden.
- [ ] AC6. Each PR: `Agent ownership check` green. CI green: `Go (vet, gofmt, test, build)` for a and b,
      `DB (migrate twice, HNSW plan + recall)` for a, `Frontend (lint, test, build)` for c. `git diff origin/main --
      migrations/ shared/` is empty.
- [ ] Docs:
      - the README API rows (part a);
      - pm-lead updates Product PRD UI-5's note after part c merges.

## Checklist
- [ ] (part c, QA nit, PR #137) `bibtex.test.js`: add a `bibName` row for `'Barnes AND Noble'` (braced) and `'Anderson Brand'` (not braced). Today no test pins the `i` flag or the word boundaries, and BibTeX splits an unbraced `AND` (`agents/reviews/B-CITE/evidence/c-04`, controlB).

## Verification
```bash
cd app
make test-unit && make lint
go test ./internal/query/ -run 'Search|Citation|Ask' -v            # a, b
go test -tags integration ./internal/query/ -run Provenance        # a (CI: db.yml)
cd frontend && npx vitest run src/lib/bibtex.test.js               # c (CI: Frontend job)
```

## Notes
- 2026-11-29 (pm-lead): Specced from Mahesh's chat request (2026-11-29, 16:30 IST): "citation authors + published
  year in /v1/ask citations, so the B-UI .bib export has authors". Blocked until ADR-0025 (shape) is Accepted.
  Checked on `41956e9`: the columns exist since `000001` and every ingest path writes them through
  `UpsertDiscoveredPaper`, so no migration is needed. Part order: a → b. c can go in parallel with a.
- 2026-11-29 (frontend-engineer): part c: In QA, PR #137 (draft, `agent/frontend/B-CITE-c` @ `fedc539`, +90/−9 in
  `bibtex.js`, `bibtex.test.js`, `fixtures.js`). ADR-0025 taken as Accepted per Mahesh (status PR arxivlens-agents #25;
  the file on `main` still says Proposed). CI 5/5 green; the Frontend job runs 271/271 tests (`bibtex.test.js` 11) and
  oxlint reports 0 warnings, the same as main. npm was not run locally (`ENOTFOUND registry.npmjs.org`). Extra beyond
  the ACs: a name containing the word "and" is braced so BibTeX doesn't split it. README unchanged (it doesn't mention
  the export). Parts a and b are not started.
- 2026-11-30 (backend-engineer): part a built on `agent/backend/B-CITE` @ `61525ca` (from `c842611`), not pushed yet.
  +261/−7 in `search.go`, `search_test.go`, `search_provenance_test.go`, new `search_metadata_integration_test.go`,
  README API rows (DLQ section untouched). `git diff origin/main -- migrations/ shared/ rag.go rag_test.go server.go`
  is empty; ownership check OK (268 lines). Two deliberate details beyond the spec text: `array_remove(p.authors, NULL)`
  (a hand-inserted NULL element would otherwise fail the pgx scan of every search that hits that paper), and the
  mapping lives in a small `paperMetadata` helper + `firstArxivYear` const in `search.go` (so it's table-testable).
  `TestSearchSQLColumnsMatchScan`/`TestSearchSQLOuterSelectOnly` had to learn the new column line (golden SQL copy
  unchanged; with main's versions they fail on the head code, so the edit is required); ranking/rerank tests are
  unmodified. Locally (Go 1.25.1 at `/usr/local/go1.25.1`, modules from pinned GitHub clones via `replace` in a scratch
  copy, never committed): build, vet, gofmt, `go test ./...` all green; integration tests ran on a local PG16 with a
  pgvector shim (halfvec as a text domain, `<=>` as a SQL cosine function, no HNSW index): `TestSearchProvenance` and
  `TestSearchProvenancePaperMetadata` PASS. 9/9 local mutants killed. CI `db.yml` (real pgvector) is the source of truth.
- 2026-11-30 (ai-engineer): part b built on `agent/ai/B-CITE` @ `152b538`, stacked on part a (`61525ca`), not pushed
  (upstream unset; push with `git push -u origin agent/ai/B-CITE`). +143/−3 in `rag.go` (6) and `rag_test.go`; ownership
  check OK (146 lines). `newCitation` is the only `Citation` constructor, so the copy (`slices.Clone` for authors) covers
  answers and all four refusal reasons with no per-path code. Tests: `TestCitationPaperMetadata`,
  `TestAskCitationsCarryPaperMetadata` (quoted, synthesized, all_citations_unsupported, verification_unavailable,
  insufficient_evidence, relevance_unavailable), `TestAskResponseShapeAndConstructor` extended, `checkEvidence` also
  compares the metadata. Locally (Go 1.25.1, pinned module clones in a scratch copy): build, vet, gofmt, full
  `go test ./...` green; 8/8 mutants killed, 1 equivalent (`[]string{}` instead of nil: `omitempty` omits both).
  Not run: `make test-py`/`lint-fe` (no Python/frontend change), `make eval` (no retrieval change; AC5 is on part a).
- 2026-11-30 (backend-engineer): part a rework r1 (QA FAIL on `61525ca`): pushed `25b73a0`. Finding 1: extended the
  outer-SELECT entry of `_GO_TO_EVAL_SQL` in `tests/test_evals_data.py` (RRF_POOL_SQL/`evals/` untouched); locally
  `pytest tests/test_evals_data.py` 296 passed, 1 skipped. Finding 4: added row `meta.00006` (Alan Turing, Ada Lovelace,
  Grace Hopper, in that stored order); AC1's row is kept as specced. The sort mutant now fails the test on local PG16 + shim.
