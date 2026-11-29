# ArxivLens: Product Requirements Document

| | |
|---|---|
| **Product** | ArxivLens |
| **Doc type** | Product PRD |
| **Owner** | Mahesh Pulivarthi |
| **Status** | v1 (MVP built), iterating |
| **Last updated** | 2026-11-01 |
| **Companion** | [Technical PRD](PRD-Technical.md) |

---

## 1. Summary

ArxivLens turns the arXiv firehose into a searchable, question-answerable research library. Users type a natural-language question and get an answer grounded in specific sections of real papers. Each claim carries a citation that links to the source PDF and has been checked to confirm the cited passage actually supports it. If nothing in the library is relevant, ArxivLens says so rather than inventing an answer.

## 2. Problem

- **Volume.** arXiv's `cs.AI` and `cs.LG` categories receive thousands of new papers a month, and no researcher can track them by reading.
- **Keyword search falls short.** arXiv search matches words in titles and abstracts. It misses papers that discuss the same idea in different terms, and it never looks inside the paper body.
- **General chatbots can't be trusted for literature work.** LLM answers about research often cite papers that don't exist or misattribute findings. Researchers need claims they can verify in one click.
- **Getting the evidence takes effort.** Even with the right paper, finding the specific section that answers a question means skimming a 20-page PDF.

## 3. Target users and personas

| Persona | Description | Core need |
|---|---|---|
| **Priya, ML researcher** | PhD student or industry researcher writing related-work sections | "What approaches exist for X, and where exactly does each paper say so?" |
| **Arjun, applied ML engineer** | Evaluating techniques to adopt in production | Fast, trustworthy answers with links to the method/experiments sections |
| **Lena, research lead** | Tracks a sub-field for a team | Keep a curated, always-fresh corpus for a set of categories |
| **Sam, platform engineer** | Operates the system | Visibility into pipeline health, failed papers, and one-command recovery |

## 4. Goals and non-goals

### Goals
1. **Grounded answers.** Every answer comes with section-level citations that are automatically checked for support.
2. **Semantic and keyword recall.** Find relevant passages whether or not they share vocabulary with the query.
3. **Fresh corpus.** Continuously ingest new papers for configured categories, and ingest any single paper on demand.
4. **Honest refusals.** When the corpus can't answer a question, say so and don't guess.
5. **Operable.** Failures are visible, explained, and replayable without data loss or duplication.

### Non-goals (v1)
- Full-corpus coverage of all of arXiv (scoped to chosen categories plus on-demand papers)
- User accounts, sharing, or multi-tenant libraries
- Non-arXiv sources (Semantic Scholar, ACL Anthology, OpenReview)
- Figure, table, and equation understanding (text only)
- Hosted SaaS deployment (local or self-hosted first)

## 5. User journeys

### 5.1 Ask a research question

```mermaid
journey
    title Priya asks a research question
    section Ask
      Opens ArxivLens UI: 5: Priya
      Types natural-language question: 5: Priya
    section Answer
      Reads synthesized answer with [1][2] markers: 4: Priya
      Hovers citation to see section + passage: 5: Priya
      Sees "supported" badge and score: 5: Priya
    section Verify
      Clicks through to arXiv PDF: 5: Priya
      Copies citation into related-work draft: 4: Priya
```

### 5.2 Add a paper that isn't in the library

```mermaid
flowchart LR
    A[User pastes arXiv ID / URL<br/>or describes a paper] --> B{Already indexed?}
    B -- Yes --> F[Show status: embedded]
    B -- No --> C[Fetch metadata + PDF from arXiv]
    C --> D[Parse sections → chunk → embed]
    D --> E[Paper appears in Library<br/>and is searchable]
```

### 5.3 Operator recovers failed papers

```mermaid
flowchart LR
    A[Paper fails 3× in pipeline] --> B[Routed to DLQ with<br/>error type, stack trace, trace ID]
    B --> C[Operator: arxivlens dlq list]
    C --> D[arxivlens dlq inspect --key id]
    D --> E[Fix root cause]
    E --> F[arxivlens dlq replay --error-type X]
    F --> G[Paper re-enters pipeline<br/>with no duplicates]
```

## 6. Features and requirements

Priority: **P0** = MVP must-have · **P1** = next · **P2** = later

Status: ✅ done (verified against the code 2026-11-01, PM-1) · ◐ partial · ⏳ not started. Every ⏳/◐ row carries an acceptance statement or a linked task spec in `agents/tasks/`.

### 6.1 Discovery and ingestion
| ID | Requirement | Priority | Status | Acceptance / task |
|---|---|---|---|---|
| ING-1 | Crawl arXiv by query/category, newest first, respecting arXiv's ~1 req / 3 s policy | P0 | ✅ | — |
| ING-2 | Download and store each paper's PDF once (versioned, content-hashed) | P0 | ✅ | — |
| ING-3 | Split papers into sections using typography; chunk into ~512-token passages with overlap, prefixed by paper + section title | P0 | ✅ | — |
| ING-4 | On-demand ingest by arXiv ID or URL from the UI | P0 | ✅ | — |
| ING-5 | "Discover" ingest: describe a paper in words → best arXiv match is ingested | P1 | ✅ | — |
| ING-6 | Scheduled continuous crawling (cron) per category | P1 | ✅ | [ING-6](../agents/tasks/ING-6.md) (ING-6a/6b/6c, #56/#57/#60/#124): `arxivlens crawl-loop` walks each configured category back to a stored `since` watermark, emits oldest-first and advances the watermark only after a full group; a second run with no new papers emits zero `papers.discovered` events; a kill + restart creates no duplicate or skipped papers (stack evidence); a Postgres advisory lock keeps it single-instance. Default categories: ADR-0005 (Proposed). Not done: a compose `crawler` profile and late-announcement lookback (deferred). |
| ING-7 | Handle new arXiv versions (v2, v3) as distinct records | P0 | ✅ | — |

### 6.2 Search and Q&A
| ID | Requirement | Priority | Status | Acceptance / task |
|---|---|---|---|---|
| QA-1 | Hybrid search combining semantic vectors and keyword (BM25) via rank fusion | P0 | ✅ | — |
| QA-2 | Cross-encoder reranking of top candidates | P0 | ✅ | — |
| QA-3 | Answers carry numbered citations `[n]` mapping to paper, section, passage, PDF link | P0 | ✅ | Each citation also carries the indexed `paper_version` (its `pdf_url` opens that version), the start `page` when recorded, and on supported citations a `quote` found in the passage (ADR-0014; AI-8a #54). |
| QA-4 | Each citation is verified (the cited passage entails the statement) and labeled supported/unsupported/unverified | P0 | ✅ | A statement that is a verbatim quote of its passage is supported by exact match; any other statement is supported when the NLI verifier's P(entailment) (`/internal/verify`, max over sentence windows) is ≥ `SupportThreshold = 0.50` (`internal/query/rag.go`). Fails closed (AI-2): when the verifier is unavailable or returns no usable score, the citation is `unverified` with score 0, never supported. Each citation has a `status` (`supported`, `unsupported` = checked and failed, `unverified` = not checked; ADR-0014), and the response lists the answer's `claims[]`, each with its markers and a per-claim status (AI-8b #65). An LLM claim whose model-given quote is not in the passage is `unsupported`; an LLM claim with no supported citation is dropped. In a written answer (`answer_kind: synthesized`) a kept claim shows only its verified citations, and failed ones are removed from the answer, so markers can skip ([ADR-0019](adr/0019-written-answers-show-verified-citations-and-quick-stage-latency.md), #120); quoted answers and refusals keep the ADR-0003 unsupported/unverified flags. |
| QA-5 | Refuse cleanly when no passage passes the relevance bar | P0 | ✅ | — |
| QA-6 | De-prioritize appendix, supplementary, and table passages unless strongly relevant | P1 | ✅ | — |
| QA-7 | Filter by arXiv category | P1 | ✅ (API) | — |
| QA-8 | LLM-generated synthesis over retrieved passages (replacing the template answer) | P0-next | ✅ | [QA-8](../agents/tasks/QA-8.md) (#46): with `LLM_MODEL` set, an LLM writes cited claims (`answer_kind: synthesized`, `prompt_version`), each verified as in QA-4; on LLM error, timeout, an unusable reply or no supported claim it falls back to the quoted answer. Without `LLM_MODEL` (or with `quick`, ADR-0018 Proposed) the answer quotes the most relevant sentence of each top passage; the old template is gone. Real-LLM eval: Mahesh's local `make eval` (Ollama, `qwen2.5:3b-instruct`, M4) passed the gate: supported 1.00, correct refusals 1.00, quick-stage p95 2.4 s; written-answer p95 16.8 s (report-only) ([EVAL-8 evidence](../agents/reviews/EVAL-8/README.md)). Running it in CI on Modal: [ADR-0021](adr/0021-real-llm-ci-eval-gate.md) (Proposed). |
| QA-9 | Streaming answers | P2 | ⏳ | Backlog (after QA-8, not yet specced). *Proposed acceptance (pm-lead, needs human approval)*: the answer text renders progressively in the UI; citations and support labels are only shown after validation finishes; the non-streaming `/v1/ask` keeps working unchanged. |

### 6.3 Library and UI
| ID | Requirement | Priority | Status | Acceptance / task |
|---|---|---|---|---|
| UI-1 | Hero search box → synthesis view with references stack | P0 | ✅ | — |
| UI-2 | Papers library listing indexed papers and status | P0 | ✅ | — |
| UI-3 | Ingest modal with progress feedback | P0 | ✅ | — |
| UI-4 | Infrastructure modal showing corpus/pipeline stats | P1 | ✅ | — |
| UI-5 | Saved questions / export citations (BibTeX) | P2 | ◐ partial | Export done: per-citation "Copy BibTeX" plus one `.bib` file for every citation of an answer ([B-UI](../agents/tasks/B-UI.md), ArxivLens #132). The entries have no `author` until citations carry authors/year (decision on the board). Saved questions: not specced; *Proposed acceptance (pm-lead, needs human approval)*: a user can save a question, it survives reload (local storage, no accounts per §4 non-goals), and re-running it re-queries the API. |

### 6.4 Operations
| ID | Requirement | Priority | Status | Acceptance / task |
|---|---|---|---|---|
| OPS-1 | Automatic retry (3× backoff) and dead-letter routing with full diagnostics | P0 | ✅ | — |
| OPS-2 | CLI to list, inspect, and replay DLQ events (with dry-run and error-type filter) | P0 | ✅ | `arxivlens dlq list/inspect/replay` with `--dry-run` and an error-type filter; `list`/`inspect` page to the end of the topic. `replay` resumes from Postgres checkpoints (migration `000004`), keeps a replay log, holds an advisory lock so a second run can't start, and republishes with deterministic IDs; the stack CI runs a replay ([B-PIPE](../agents/tasks/B-PIPE.md), ArxivLens #133/#134; [design](design/OPS-H7.md)). Parking records that fail on every replay ("known-poison") is an open decision. |
| OPS-3 | Reprocessing never creates duplicate rows or embeddings | P0 | ✅ | — |
| OPS-4 | Per-paper status lookup (`discovered → downloaded → chunked → embedded`) | P0 | ✅ | — |
| OPS-5 | End-to-end trace ID across all stages | P1 | ✅ (propagation) | — |
| OPS-6 | Metrics dashboard (throughput, lag, DLQ depth) | P2 | ⏳ | Backlog (not yet specced; needs the Prometheus metrics item from Technical PRD §11 first). *Proposed acceptance (pm-lead, needs human approval)*: a view showing per-stage throughput, consumer lag per group, and DLQ depth per topic, refreshed at least every 30 s. |

## 7. Experience principles

1. **Evidence first.** Citations are the product, and the answer text summarizes them.
2. **Say "I don't know."** A refusal beats a confident hallucination.
3. **One click to the source.** Every claim reaches its PDF in one click.
4. **Fast enough to stay in flow.** Search results in about a second.

## 8. Success metrics

Datasets and the gate come from EVAL-1 ([PR #2](https://github.com/MaheshPulivarthi18/ArxivLens/pull/2), merged as `a959d03`).
`make eval` runs `scripts/eval_gate.py`, which runs the retrieval and answer evals and exits non-zero unless every gated check passes.
Thresholds are mirrored in `evals/thresholds.json`; change them only through an Accepted ADR.

| Category | Metric | Target (v1) | Dataset | Measured by |
|---|---|---|---|---|
| **Quality** | Retrieval Recall@5 on eval set | ≥ 0.80 | `evals/retrieval.jsonl` (papers in `evals/corpus.txt`) | `make eval` → `scripts/evaluate_retrieval.py`, gated on the "Hybrid RRF + Rerank" mode (`retrieval_recall_at_5_min`). Recall@5 is paper-level ([ADR-0006](adr/0006-recall-at-5-definition.md), Accepted): ranked chunks deduped to arXiv IDs, `\|top-5 papers ∩ relevant\| / \|relevant\|`; chunk precision@5 is reported but not gated. The gated mode reranks a 20-candidate RRF pool and sorts by rerank score, the same ordering `/v1/search` and `/v1/ask` use since [RET-1](../agents/tasks/RET-1.md) ([PR #9](https://github.com/MaheshPulivarthi18/ArxivLens/pull/9)) merged (ADR-0010) |
| | MRR / NDCG@5 (hybrid + rerank vs. BM25 baseline) | Hybrid+rerank beats both single-mode baselines | `evals/retrieval.jsonl` | `make eval` (`hybrid_rerank_beats_baselines`): beats BM25 and dense on both MRR and NDCG@5, on the same paper-level ranking (ADR-0006) |
| | % citations marked *supported* | ≥ 90% | `evals/answer.jsonl` | `make eval` → `scripts/evaluate_answers.py` (`supported_citation_rate_min`). Fail closed since [AI-2](../agents/tasks/AI-2.md) (#11): a citation that could not be checked is `unverified`, never counted as supported |
| | Correct refusal rate on out-of-corpus questions | ≥ 95% | `evals/refusal.jsonl` | `make eval` → `scripts/evaluate_answers.py` (`correct_refusal_rate_min`) |
| **Latency** | `/v1/search` p95 | < 1.5 s | `evals/retrieval.jsonl` queries | Not gated yet — [EVAL-2](../agents/tasks/EVAL-2.md). Reference hardware: Technical PRD §9 (Proposed) |
| | `/v1/ask` p95 | < 3 s | `evals/answer.jsonl` + `evals/refusal.jsonl` | `make eval` → `scripts/evaluate_answers.py` (`ask_p95_latency_ms_max`). Times the **quick stage** (`"quick": true`, the answer a reader sees first; [ADR-0019](adr/0019-written-answers-show-verified-citations-and-quick-stage-latency.md)); the written answer is timed as `ask_full_p95_ms`, report-only. Gated on the reference GPU profile only (Technical PRD §9) |
| | On-demand ingest (single paper) | < 60 s | — | Not automated. Manual: `time curl -X POST localhost:8080/v1/papers/ingest -H 'Content-Type: application/json' -d '{"arxiv_id":"<id>"}'` on the Technical PRD §9 reference machine (Proposed) |
| **Reliability** | Papers stuck outside `embedded` or DLQ | 0 | Pipeline run over `evals/corpus.txt` | `make test-full` (M2 pipeline) + `arxivlens status` / `arxivlens dlq list`; not a single automated check yet |
| | Duplicate chunks after replay/redelivery | 0 | Fixture paper in M4 | `make test-full` → `tests/test_m4_chaos.py::test_idempotency_duplicate_event_row_invariance` |
| **Engagement** | Citation click-through rate | ≥ 30% of answers | — | Not measured: no UI telemetry exists, and adding it needs a product decision (local-first, no accounts) |

Other tools: `scripts/benchmark_hnsw.py` (vector-index latency sweep) and the M3 suite (`tests/test_m3_query.py`, functional checks of search, ask, and refusal).

## 9. Release plan

```mermaid
timeline
    title ArxivLens milestones
    M0 : Core ML skeleton : parse, chunk, embed, cite-validate on one paper
    M1 : Infrastructure : Postgres+pgvector, Kafka, MinIO via Docker
    M2 : Pipeline : crawl → download → process → embed over Kafka
    M3 : Query : hybrid RRF search, rerank, cited /v1/ask, refusals
    M4 : Resilience : idempotency layers, DLQ, replay, chaos tests
    M5-M6 : Observability & eval : traceparent, Recall/MRR/NDCG, HNSW sweep
    Next : LLM synthesis, scheduled crawl, containerized workers, dashboards
```

## 10. Risks and mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| arXiv rate limits / blocking | Ingestion stalls | Built-in 3 s rate limit, descriptive User-Agent, resumable via Kafka offsets |
| Poor PDF parsing (two-column, scanned) | Bad chunks → bad answers | Typography heuristics, section prefixing, DLQ for parse failures, replay after fixes |
| Quoted answers feel shallow without an LLM | Low perceived value | With `LLM_MODEL` set an LLM writes the answer (QA-8); without one, answers quote the passages verbatim (ADR-0023), which is honest but terse |
| Hallucinated citations once an LLM is added | Trust loss | Marker range check, per-sentence support scoring, unsupported badge |
| Embedding model change | Re-index cost | Embeddings keyed by `(chunk_id, model)`, so models can co-exist during migration |

## 11. Open questions

Each question is tracked by an ADR. All are **Proposed**; only the owner sets Accepted or Rejected.

1. Which LLM provider or local model should drive synthesis, and how much latency and cost is acceptable? → [ADR-0001](adr/0001-llm-provider-and-budget.md)
2. Should unsupported citations be hidden, flagged, or trigger regeneration? → [ADR-0003](adr/0003-unsupported-citation-policy.md)
3. Which categories form the default continuously crawled corpus? → [ADR-0005](adr/0005-default-crawl-categories.md)
4. Is multi-user or hosted deployment in scope for v2? → [ADR-0007](adr/0007-multi-user-hosted-v2-scope.md)
5. How is Recall@5 defined for the §8 target (paper-level or chunk-level)? → [ADR-0006](adr/0006-recall-at-5-definition.md)
