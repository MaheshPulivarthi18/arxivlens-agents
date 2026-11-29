# ADR-0025: Authors and published year on `/v1/ask` citations (and `/v1/search` hits)

- **Status:** Accepted (Mahesh, 2026-11-29 17:18 IST, in chat: "accept")
- **Date:** 2026-11-29
- **Deciders:** Mahesh Pulivarthi (only the human owner sets Accepted/Rejected)
- **Blocks:** B-CITE

## Context
Mahesh asked for this on 2026-11-29 (16:30 IST, in chat). He wants citation authors and the published year in
`/v1/ask` citations so that the B-UI `.bib` export (ArxivLens #132) has an `author` field. Today
`frontend/src/lib/bibtex.js` writes no `author` ("the API has none"). It takes `year` from the arXiv ID
(`arxivYear`), and its header says "Author fields are not included: ArxivLens does not return authors yet". The
scope is agreed. This ADR only asks Mahesh to approve the **shape**, because the HTTP API is a shared contract
(AGENTS.md §2: routes in `internal/query/server.go` and the README API table).

**The data already exists. No migration is needed.** Checked at app `main` `41956e9`:
- `migrations/000001_init_schema.up.sql:11-13`: `papers.authors TEXT[]` and `papers.published_at TIMESTAMPTZ`
  have existed since the first schema.
- They are written by every ingest path through `db.UpsertDiscoveredPaper` (`internal/db/db.go:107`, which also
  overwrites them on conflict): the one-shot crawler (`internal/crawler/crawler.go:125`, parsed from the Atom
  `<author><name>` and `<published>` at `:184-210`), `crawl-loop` (`internal/crawler/loop.go:261`) and on-demand
  ingest (`internal/query/ingester.go:225-239`).
- `<published>` in the arXiv Atom feed is the **first version's** date. The year from it matches what
  `arxivYear` derives from the ID today, and arXiv's own BibTeX export uses the same year.
- Gaps the API must tolerate:
  - Rows inserted by tests or by hand have `authors` NULL.
  - When `<published>` fails to parse, the crawler stores Go's zero time (`0001-01-01`), not NULL
    (`crawler.go:199-200`, error ignored).
  - So "unknown" means: NULL or empty authors, or a NULL published date or one before 1991 (arXiv's first year).
- Nothing reads these columns on the query path yet: `hybridSearchSQL` (`internal/query/search.go:126-149`) selects
  only `p.arxiv_id, p.title, p.version` from `papers`.

## Options
1. **Additive, optional `authors` + `published_year` on citations and search hits (recommended).**
   - `/v1/ask` `citations[]` and `/v1/search` `hits[]` each get two fields:
     - `authors?: [string]`: `papers.authors` in arXiv order, names as stored. It is omitted when unknown (NULL or
       empty), never `null`.
     - `published_year?: int`: the UTC year of `papers.published_at`. It is omitted when unknown (NULL, or a year
       before 1991).
   - Both use `omitempty`, like `page?` and `quote?`. Old clients ignore them. Clients that already read them must
     treat a missing field as unknown.
   - On refusals (ADR-0003/ADR-0011 evidence citations) they are present exactly as on answers: they describe the
     paper, not the verification.
   - *Pros:* additive and backward compatible. One SQL change feeds both endpoints, because `SearchHit` is what
     `/v1/search` serializes and what `newCitation` copies from. BibTeX needs only these two fields.
   - *Cons:* the full author list can be long (consortium papers have hundreds of authors), which makes a 5-citation
     response bigger. That is acceptable at this scale. A cap can come later if it shows up in p95.
2. **Same fields on `/v1/ask` citations only.** The `SearchHit` fields are tagged `json:"-"` and copied into
   `Citation`.
   - *Pros:* the smallest contract surface.
   - *Cons:* `/v1/search` users (the search-results UI, the eval) can't show authors, so a second ADR would follow.
     It costs the same amount of code.
3. **`published_at` as a full date (`"2024-01-05"`) instead of a year.**
   - *Pros:* lossless, and BibTeX could also get `month`.
   - *Cons:* exposes a value that is wrong for the zero-time rows unless it is filtered the same way, and nothing
     needs the day today. It can be added later without breaking `published_year`.
4. **Nested `paper: {authors, published_year}` object.**
   - *Pros:* groups paper metadata.
   - *Cons:* inconsistent with today's flat citation (`arxiv_id`, `title`, `paper_version` are flat), and more
     client code.

## Recommendation (from pm-lead)
**Option 1.** Two optional, additive fields, `authors` and `published_year`, on both `/v1/ask` citations and
`/v1/search` hits. They are omitted when unknown, so nothing breaks for existing clients and no migration is needed.
The BibTeX export then writes `author = {A and B and C}` (escaped) and prefers `published_year` over the ID-derived
year, falling back to `arxivYear` when the field is absent.

## Decision
**Option 1, accepted by Mahesh on 2026-11-29.** Two optional, additive fields, `authors: [string]` and `published_year: int`, on `/v1/ask` citations and `/v1/search` hits. Both are omitted when unknown, and no migration is needed. It is built as B-CITE (KAN-138) in three PRs: a (backend) → b (ai), with c (frontend) in parallel.

## Consequences
- **No migration.** The columns exist and are populated (see Context).
- **One bundle, B-CITE, delivered as three PRs.** The ownership check (`.github/scripts/ownership-check.sh`) allows
  one role's paths per `agent/<role>/*` branch, so one cross-area PR would fail CI. The parts, in this order:
  - **a. backend** (`internal/query/search.go`, its integration test, the README API rows for `/v1/search` and
    `/v1/ask`):
    - select `p.authors` and the published year in `hybridSearchSQL`;
    - add `SearchHit.Authors []string \`json:"authors,omitempty"\`` and
      `SearchHit.PublishedYear int \`json:"published_year,omitempty"\``;
    - map NULL to absent and years < 1991 to absent.
    - `server.go` needs no route or handler change.
  - **b. ai** (`internal/query/rag.go`, `rag_test.go`): the same two fields on `Citation`, with `newCitation`
    copying them (it copies the slice, so a citation never aliases the hit). After a merges.
  - **c. frontend** (`frontend/src/lib/bibtex.js`, its tests and fixtures, and `README.md` only if it describes the
    export):
    - write `author` (joined with ` and `, escaped);
    - use `published_year`, else fall back to `arxivYear`;
    - say "author missing" in the header only when some exported entry lacks authors.
    - It can be built in parallel with a, because it runs against fixtures and the fields are optional. It is safe
      to merge in any order.
- README API table (`/v1/search` and `/v1/ask` rows) lists `authors?` and `published_year?`.
- Eval unaffected: retrieval order, scores and the gate don't change. The `/v1/search` p50/p95 (B-QUAL,
  report-only) should be compared before and after part a, because the query reads two more columns.
- Product PRD UI-5 (BibTeX export) gains authors. pm-lead updates the status note after part c merges.
