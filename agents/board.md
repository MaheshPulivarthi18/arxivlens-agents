# Board

Last updated: 2026-11-29 by pm-lead (Mahesh's 16:30 IST chat decisions: ADR-0011, ING-8, "Appendices", DLQ parking, citation authors; new B-ASK, B-DLQ2, B-CITE). App `main` = `41956e9`.
Open ArxivLens PRs: #131 (B-QUAL, draft). Open docs PRs: arxivlens-agents #23 (PRD status for B-UI/B-PIPE), #24 (ADR-0011 Accepted).
The old per-task board (2026-11-27 and earlier) is in `git log -p agents/board.md`.

Rules: one ticket = one coherent outcome = one PR (~800 lines max). Findings go back into the same PR or onto the
ticket's `## Checklist`, never into new tickets. WIP: 2 active PRs per developer (AGENTS.md §3).

## Active
| # | Bundle | Outcome | Owner | Tier | Size | Branch | Status |
|---|---|---|---|---|---|---|---|
| 1 | [B-QUAL](tasks/B-QUAL.md) | `/v1/search` p50/p95 in every eval (report-only, ADR-0012); section-extraction scorer (from `d2ad9c5`) | ai-engineer | Large (short design) | ~920 (754 carried; one PR, cap waived) | `agent/ai/B-QUAL` | #135 merged (`41956e9`). #131 QA PASS r2; `main` merged in at `1416998`, eval run 46254022956 running. When it shows `n=20/78` + `GATE: PASS`: PM final review → raise |
| 2 | [EVAL-8](tasks/EVAL-8.md) | Real-LLM answer eval in CI on Modal | **Mahesh** | Large (ADR-0021) | his call | — | Mahesh building (2026-11-29) |
| 3 | [B-ASK](tasks/B-ASK.md) | `/v1/ask` refuses with evidence when the reranker is down (ADR-0011, absorbs AI-5); "Appendices" counts as auxiliary | ai-engineer | Large (no design doc; ADR-0011 is the design) | 210 | `agent/ai/B-ASK` | In QA: draft PR #136 (`4b696a5`), CI 6/6 green. AC10 eval to dispatch on the final head. `api.py` sub-question open |
| 4 | [B-DLQ2](tasks/B-DLQ2.md) | DLQ replay parks records that keep failing; `dlq parked` / `dlq unpark` | backend-engineer | Large ([design](../docs/design/B-DLQ2.md) approved) | ~790 (≤ 850 approved) | `agent/backend/B-DLQ2` | Design approved with conditions C1–C5 (2026-11-29). Build starts after B-ASK merges (`README.md` shared) |
| 5 | [B-CITE](tasks/B-CITE.md) | Citations and search hits carry `authors` and `published_year`; `.bib` gets `author` | backend → ai; frontend in parallel (3 PRs) | Large (ADR-0025 is the design) | ~210 | `agent/{backend,ai,frontend}/B-CITE` | Blocked (needs ADR-0025). Part b also waits for B-ASK (`rag.go`) |

B-UI and B-PIPE are done (KAN-134 Done).

## Decisions for Mahesh
| Decision | Question | Unblocks |
|---|---|---|
| [ADR-0021](../docs/adr/0021-real-llm-ci-eval-gate.md) (KAN-127) | Real-LLM eval in CI: which runs (A–C), could-not-run rules R1–R4, PR replay (P1–P3), monthly budget | EVAL-8 (you build it) |
| [ADR-0025](../docs/adr/0025-citation-authors-year.md) | Approve the shape of the citation metadata Mahesh asked for: optional `authors: [string]` + `published_year: int` on `/v1/ask` citations and `/v1/search` hits (additive, no migration), or one of Options 2–4 | [B-CITE](tasks/B-CITE.md) |
| ADR-0011 sub-question (on PR #24) | Remove the bi-encoder fallback in `/internal/rerank`, so a reranker that failed to load returns 503 and triggers the new refusal? pm-lead recommends yes | ~30 lines added to B-ASK (its Checklist) |
| [ADR-0012](../docs/adr/0012-search-p95-gate.md) | Gate `/v1/search` p95 ≤ 1500 ms (any machine / GPU only), or keep it report-only? B-QUAL reports it either way | the gate key (a few lines, no ticket) |
| [ADR-0018](../docs/adr/0018-two-stage-ask-and-answer-kind.md) | Accept the two-stage `/v1/ask` shape (`quick`, `answer_kind`, `insufficient_evidence`) as built in #46 | nothing blocked; makes the contract final |
| [ADR-0004](../docs/adr/0004-on-demand-ingest-path.md) | Should on-demand ingest go through Kafka (same idempotency/DLQ) instead of running synchronously? | backlog item |
| [ADR-0005](../docs/adr/0005-default-crawl-categories.md) | Default `crawl-loop` categories | nothing (they're configurable) |
| [ADR-0013](../docs/adr/0013-search-plan-cache-and-hnsw.md), [0007](../docs/adr/0007-multi-user-hosted-v2-scope.md)–[0009](../docs/adr/0009-long-context-embedding-model.md) | Plan cache vs HNSW; v2 multi-user scope; HNSW at scale; long-context embedder | nothing now |
| FE-3 design Q3/Q6 | Show a full-stage `insufficient_evidence` (the writer says the passages don't answer) under the quoted answer, and offer "Search arXiv & Index"? | nothing (today: hidden) |
| Near-miss review (EVAL-6) | Review the 15 rows of `evals/refusal_near_miss.jsonl` (`n005`, `n009` first) | `reviewed_by` values |

## Done (merge ranges)
| ArxivLens PRs | Merged | What |
|---|---|---|
| #131–#135 | 2026-11-28/29 | B-UI (#132: quote in passage, `arXiv:IDvN · § · p. N`, PDF at page, cited-by rows, `.bib` export), B-PIPE (#133/#134: resumable, locked DLQ replay with deterministic IDs; crawl politeness), eval step budget 75 min (#135) |
| #122–#130 | 2026-11-27/28 | LLM provenance in eval results (EVAL-8c), prefetch fixes (OPS-H21), `crawl-loop` + lock (ING-6c, completes ING-6), embedder content-hash save (AI-13), processor chunk-row lock (OPS-H6f), claims list + marker focus (FE-4a), aux-section word boundary (AI-14b), form-control outline guard (FE-0j/0k) |
| #113–#121 | 2026-11-21/22 | ADR-0019 verified-only written citations + quick-stage gate, ADR-0020 fp16 reranker, eval fail-closed shapes, harness timeouts, rerank/verify concurrency tests |
| #85–#112 | 2026-11-20/21 | Citation status chips + refusal panel (FE-3a/3b), theme + primitives (FE-0b–0i), DLQ list/inspect CLI (OPS-H7a2/a2b), reprocess drops stale vectors (OPS-H6d/6e), CI `-race`, Python light/ML split, arXiv limiter tests |
| #51–#84 | 2026-11-19/20 | `/v1/ask` citation status/provenance + `claims[]` (AI-8a/8b), pages (ING-11b), crawl watermarks + loop (ING-6a/6b), DLQ reader (OPS-H7a), Vitest + research theme (FE-1, FE-0), real-Postgres CI, first eval baseline (EVAL-4) |
| ≤ #50 | 2026-11-02 … 11-15 | RRF + rerank, refusals, retry/DLQ, compose stack (OPS-H1), eval gate (EVAL-1/3), Mahesh's #43/#44/#46/#47 (GPU reranker, NLI verification, quoted answers, LLM synthesis, GPU reference profile) |

## Backlog (not ticketed; becomes a bundle only when Mahesh agrees)
- From the Technical PRD §11 roadmap: OTLP span export (P1); Prometheus metrics + OPS-6 dashboard (P2); auth + rate limiting on the query API, needed before any shared deployment (P2); streaming answers QA-9 (P2); saved questions (rest of UI-5).
- Deferred in the reset (2026-11-28): OPS-H6g lock-strength pins; ING-6d compose `crawler` profile; ING-6e late-announcement lookback; OPS-H22 prefetch classification pins; the small test/style follow-ups listed on the old board.
- Ideas that need an ADR first: a migration version ledger (`schema_migrations`); the query service reporting its runtime `--model`; an upper bound on `max_citations`; deduping v1/v2 near-duplicate chunks in search (product rule).
