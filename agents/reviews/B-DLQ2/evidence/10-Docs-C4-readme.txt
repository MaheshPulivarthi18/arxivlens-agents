$ bash -c git diff origin/main...HEAD -- README.md | cat
diff --git a/README.md b/README.md
index d325328..dc51691 100644
--- a/README.md
+++ b/README.md
@@ -187,7 +187,9 @@ arxivlens status   --arxiv-id <id>
 arxivlens query    [--port 8080] [--embedder-url http://localhost:8081] [--model BAAI/bge-base-en-v1.5]
 arxivlens dlq list    [--topic papers.downloaded.dlq] [--partition P] [--from P/O] [--page-size 50] [--all]
 arxivlens dlq inspect [--topic ...] [--key <arxiv_id>]
-arxivlens dlq replay  [--topic ...] [--error-type PdfParseError] [--limit 100] [--dry-run]   # needs a migrated PostgreSQL
+arxivlens dlq replay  [--topic ...] [--error-type PdfParseError] [--limit 100] [--max-replays 3] [--dry-run]   # needs a migrated PostgreSQL
+arxivlens dlq parked  [--topic ...]
+arxivlens dlq unpark  [--topic ...] --event-id <id> [--dry-run]
 ```
 
 **Scheduled crawl.** `crawl-loop` runs a pass every `--interval` (at least `1m`, counted from the end of a pass; SIGINT/SIGTERM
@@ -215,8 +217,8 @@ can be pasted as-is) or `end of topic (high watermarks at start: 0=H0 1=H1 ...;
 `inspect` on an empty topic prints `No DLQ events in topic: <T>`. Every error is printed once, as `Error: ...`.
 
 **DLQ replay.** `dlq replay` republishes the DLQ's unresolved records, in partition then offset order, up to the high watermarks
-taken at the start, with `attempt` reset to 0. It keeps its progress in PostgreSQL (`dlq_replay_checkpoints`, `dlq_replay_log`,
-migration `000004`), so it needs `DATABASE_URL` and `arxivlens migrate`; without them it fails before reading Kafka.
+taken at the start, with `attempt` reset to 0. It keeps its progress in PostgreSQL (`dlq_replay_checkpoints`, `dlq_replay_log`, `dlq_replay_parked`,
+migrations `000004` and `000006`), so it needs `DATABASE_URL` and `arxivlens migrate`; without them it fails before reading Kafka.
 - **Resumable:** repeated `--limit N` runs work through the whole DLQ; each record is resolved once (replayed, or
   `unreplayable` when there is nothing valid to republish). A record is marked resolved only after the broker acked its publish,
   so a crash re-publishes at most that record, with the same `event_id` (the consumers' idempotency absorbs it).
@@ -231,7 +233,22 @@ migration `000004`), so it needs `DATABASE_URL` and `arxivlens migrate`; without
 - **Event IDs:** a replayed full envelope keeps its `event_id`. A raw payload (not a full envelope) is wrapped in a new envelope whose
   `event_id` is a ULID derived from the DLQ record's (topic, partition, offset), so every replay of it has the same ID. Its time part (and
   `occurred_at`) is the DLQ record's Kafka timestamp, not the original event's.
-- **Reset a DLQ** (replay everything again): `DELETE FROM dlq_replay_log WHERE dlq_topic = $1; DELETE FROM dlq_replay_checkpoints WHERE dlq_topic = $1;`
+- **Parking (`--max-replays N`, default 3; `0` turns it off):** an input that is permanently broken (a corrupt PDF) fails again
+  after every replay, and the consumer writes a new DLQ copy each time. Before publishing, replay counts how often the record's
+  `event_id` was already replayed (since its last unpark). At N it **parks** the copy instead: resolved, nothing published, a
+  line `P/O  PARKED  <event_id>  (replayed N times; unpark: arxivlens dlq unpark --topic T --event-id X)`, and `parked=K` in the
+  summary. So the original failure plus N failed replays is the last copy that loops. Only records that pass `--error-type` are
+  counted or parked, parked records don't use up `--limit`, and `--dry-run` prints `would park`. The count uses the existing
+  `dlq_replay_log` rows, so on the **first run after deploying this**, an event that has already looped N times parks at once:
+  run `--dry-run` first to see which. A downstream outage that lasts through N replays can park a healthy event; unpark it.
+- **`dlq parked`** lists one line per parked event (its newest parked copy):
+  `P/O  event_id  paper_id  error_type  replays=N  parked_at`, then `N parked` (or `No parked records in <T>`). It reads PostgreSQL only.
+- **`dlq unpark --event-id X`**, after you fixed the cause (re-uploaded the PDF, deployed a parser fix): it takes the replay lock,
+  re-reads X's newest parked copy from Kafka, publishes it once and prints `P/O  UNPARKED X -> <target>`. After `unpark`, the event
+  gets N tries in total, counting the unpark's own publish; if it fails all of them it parks again. A copy already deleted by Kafka
+  retention can't be unparked (`expired ... re-ingest the paper instead`): re-ingest the paper. An unknown or already-unparked
+  event_id exits 1 with `no parked record for event_id X in T`.
+- **Reset a DLQ** (replay everything again): `DELETE FROM dlq_replay_log WHERE dlq_topic = $1; DELETE FROM dlq_replay_checkpoints WHERE dlq_topic = $1; DELETE FROM dlq_replay_parked WHERE dlq_topic = $1;`
 
 ---
 

[exit code 0]
