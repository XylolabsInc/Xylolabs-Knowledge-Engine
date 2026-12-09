# Architecture: xylolabs-kb

## Component Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                          xylolabs-kb process                        │
│                                                                     │
│  External Sources          Connectors           Internal            │
│  ─────────────────         ──────────           ────────            │
│                                                                     │
│  ┌───────────┐            ┌──────────────┐                          │
│  │  Slack    │◄──WS/API──►│   Slack      │                          │
│  │  API      │            │   Connector  │──┐                       │
│  └───────────┘            └──────────────┘  │                       │
│                                             │                       │
│  ┌───────────┐            ┌──────────────┐  │   ┌───────────────┐  │
│  │  Google   │◄──REST────►│   Google     │──┼──►│  KB Engine    │  │
│  │  APIs     │            │   Connector  │  │   │ (orchestrator)│  │
│  └───────────┘            └──────────────┘  │   └───────┬───────┘  │
│                                             │           │           │
│  ┌───────────┐            ┌──────────────┐  │           │           │
│  │  Notion   │◄──REST────►│   Notion     │──┘           │           │
│  │  API      │            │   Connector  │              │           │
│  └───────────┘            └──────────────┘              │           │
│                                                         │           │
│                         ┌───────────────────────────────┼─────┐    │
│                         │                               │     │    │
│                  ┌──────▼──────┐   ┌───────────┐  ┌────▼───┐  │    │
│                  │   Storage   │   │  Worker   │  │  API   │  │    │
│                  │  (SQLite +  │   │ Scheduler │  │ Server │  │    │
│                  │    FTS5)    │   └───────────┘  └────────┘  │    │
│                  └──────┬──────┘                              │    │
│                         │                                     │    │
│                  ┌──────▼──────┐                              │    │
│                  │ Attachment  │                              │    │
│                  │ (not wired) │                              │    │
│                  └─────────────┘                              │    │
│                         └──────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────┘
```

## Component Descriptions

### `internal/kb`: Domain layer

Contains:

- **`types.go`**: domain types such as `Document`, `Attachment`, `SearchResult`, `SearchQuery`, `SyncState` and `Stats`, plus the two interfaces (`Storage`, `Connector`)

This package has no dependencies on any other internal package.

### `internal/storage`: Persistence layer

Implements `kb.Storage` using SQLite + FTS5.

Responsibilities:
- Schema creation and migration on startup
- `UpsertDocument`: inserts a document, or updates the existing row with the same `id`, and updates the FTS5 virtual table atomically
- `Search`: queries the `fts_documents` FTS5 table, joins with `documents` for full fields, returns results ranked by column-weighted BM25 plus a recency bonus for documents under 90 days old, with snippets
- `GetSyncState` / `SetSyncState`: cursor persistence for incremental sync
- `UpsertAttachment` / `GetAttachments`: attachment record management
- `GetStats`: aggregate counts via SQL aggregation

Uses `modernc.org/sqlite` (pure Go, no CGO). The database file path is configured via `DB_PATH`.

### `internal/slack`: Slack connector

Implements `kb.Connector` for Slack.

Two modes run concurrently:

1. **Socket Mode listener** (`Start`): opens a WebSocket connection to Slack's Socket Mode API. Handles real-time `message`, `channel_created` and `channel_rename` events (an `app_mention` event has no handler; a mention of the bot is detected in the text of the `message` event) and ingests messages as `Document` values via `engine.Index`.

2. **Periodic full sync** (`Sync`): called by the Worker scheduler at `SLACK_SYNC_INTERVAL`. Uses `conversations.history` and `conversations.replies` to fetch messages the bot may have missed (e.g., posted while the process was down). Respects the `SyncState` cursor (a Slack timestamp string) to fetch only new messages.

**Auto-join channels:** During each sync, the connector joins all public channels the bot is not a member of. It also listens for `channel_created` events and auto-joins newly created public channels in real-time.

**DM event filtering:** Slack can deliver `message.im` events for DM channels the bot is not a participant in. Replying to those returns `channel_not_found` and the user sees no reply. The connector keeps two in-memory caches, `accessibleIMs` (positive, populated from `conversations.list?types=im` at startup and every 10 minutes) and `deniedIMs` (negative, 1-hour TTL), and checks them in `imAccessible()` before routing a DM event to the bot handler. On cache miss it falls back to a single `conversations.info` call and caches the verdict. Events from unreachable DMs are dropped before any Gemini round-trip.

Message threading: reply documents set `ParentID` to the root message's `SourceID`, `<channel_id>-<thread_ts>`, not to its generated document `ID`.

### `internal/google`: Google Workspace connector

Implements `kb.Connector` for Google Workspace. Polling-only (no push channel).

`Sync()` performs:
1. Lists files in configured Drive folders (or all accessible files) using the Drive Changes API with a page token stored as the `SyncState` cursor
2. For Google Docs: exports the file as plain text through the Drive API (`Files.Export`)
3. For Google Sheets: exports the file as CSV through the Drive API (`Files.Export`)
4. For Google Slides: exports the file as plain text through the Drive API (`Files.Export`)
5. For other file types (PDFs, images, Office docs): downloads and extracts content via the Extractor
6. Syncs Google Calendar events (past 90 days to next 90 days) across all accessible calendars, including attendees, location, and description

Auth auto-detects credential type from the JSON file: service account keys use JWT, and OAuth2 credentials use the token read from `GOOGLE_TOKEN_FILE`. The service has no consent flow and never writes that file.

### `internal/notion`: Notion connector

Implements `kb.Connector` for Notion. Polling-only.

`Sync()` performs:
1. Starting from each root page in `NOTION_ROOT_PAGES`, recursively walks the page tree. If that variable is empty, it lists every page the integration can access through the Search API instead
2. Fetches block content for each page and concatenates block text into `Document.Content`
3. Database pages are treated as individual documents

### `internal/attachment`: Attachment manager

A download helper that no other package imports. The indexing pipeline keeps no attachment files and does not use `ATTACHMENT_PATH`; connectors record attachment metadata only (name, MIME type, size, source URL), so `LocalPath` stays empty. `Handler.Download` stores a fetched file under `{base path}/{first 8 characters of the document ID}/{YYYY-MM}/{filename}`.

Handles:
- Authorization headers (Slack requires `Authorization: Bearer <token>`, Google requires OAuth token)
- MIME type detection when the source provides none
- File size accounting for stats

### `internal/worker`: Background scheduler

Runs a ticker per enabled connector. At each interval:
1. Calls `connector.Sync()`
2. Logs success or error and keeps an error count per job
3. Does not write `SyncState`: each connector's `Sync()` writes its own

Worker goroutines respect the `done` channel for graceful shutdown.

### `internal/api`: HTTP REST API

Thin HTTP layer using the Go standard library (`net/http`). Reads directly from `kb.Storage`. NGINX fronts the worker over HTTPS in production.

The production console and protected API share a cookie-based session. The worker checks the session on remote requests and checks `X-CSRF-Token` on writes. Host-local jobs use the direct loopback listener. See the [API authentication instructions](../README.md#authentication).

Routes:
- `GET /health` checks service health and requires no session
- `GET /api/v1/search`: full-text search with filter parameters
- `GET /api/v1/documents`: list documents with source/since/limit/offset/order filters (used by kb-gen, which passes `order=asc` so incremental runs drain oldest-first)
- `GET /api/v1/documents/{id}`: single document fetch
- `GET /api/v1/stats`: `GetStats` result
- `GET /api/v1/sources`: scheduler status + sync state for all sources
- `POST /api/v1/sync/{source}`: triggers immediate `Sync()` call on the named connector

### `internal/bot`: Slack bot handler

Implements Slack bot response logic (requires `GEMINI_API_KEY` or `LLM_API_KEY`; `KB_REPO_DIR` is optional, and without it the bot loads no repo context and saves no LEARN blocks).

Responsibilities:
- Handle @mentions, DMs and replies in tracked threads, which the Slack connector forwards from `message` events
- Extract user questions and attached files
- Load knowledge context from the markdown KB repo via `kbrepo.Reader`
- Build Gemini prompt with KB context + user question + attachment content
- Call Gemini API with function declarations to generate grounded responses
- Execute tool calls (Google Drive write, Notion write) in a multi-turn loop (up to 13 rounds, with a forced no-tools final call when the model is still tool-calling at the limit)
- Post replies to Slack threads or DMs
- Default response language is English (the built-in system prompt tells the model to reply in the language the user writes in; the repo's `system-prompt.txt`, which `scripts/deploy.sh` uploads and `SYSTEM_PROMPT_FILE` can load, makes Korean the default instead)

Additional behaviors:
- **Function calling (tool use)**: supports the `internal/tools` registry (49 tools spanning Google Drive / Docs / Sheets / Slides / Calendar / Tasks / Gmail, Notion, scheduled jobs, URL screenshots, knowledge-base search, and cross-channel `send_message`). Uses Gemini's native function calling API with explicit `toolConfig` (mode: AUTO).
- **Tool iteration fallback**: if the loop exits with the last `genResp` still containing `function_calls` (the model never produced text within the budget), the handler issues one more `gemini.Generate` call with `Tools = nil` to force a final text response. Without this guard the bot would post an empty Block Kit message, which Slack drops silently and looks like silence to the user.
- **Empty-response guard**: if the response text is empty after `===SKIP===` / `===LEARN===` / `===REACT===` stripping and a reaction was requested, the handler skips `PostReply` entirely (so Slack never receives an empty message) but still emits the reaction.
- **Thread tracking**: the bot maintains a dual cache (positive cache for tracked threads, 5-minute negative cache for non-bot threads) to enable thread continuation without @mentions
- **Multi-turn context**: up to 20 prior thread messages are fetched and included as conversation history
- **LEARN blocks**: when users share factual information, the bot extracts `===LEARN:===...===ENDLEARN===` blocks from Gemini responses and saves them to the KB repo via `kbReader.SaveFact()`
- **Slack mrkdwn conversion**: `**bold** → *bold*`, `[text](url) → <url|text>`, `## Header → *Header*`. Uses Block Kit with explicit mrkdwn type
- **Reply length**: capped at 10,000 characters overall, then split into 3,000-character Slack Block Kit sections at paragraph or line boundaries
- **Identity**: the system prompt tells the model to identify as "Xylolabs Knowledge Engine" and not to disclose backend models or internal tool names

The bot only activates when `GEMINI_API_KEY` or `LLM_API_KEY` is set. Slack ingestion can still run without either key.

### `internal/tools`: Tool executor for write operations

Manages Google Drive and Notion write operations, invoked by the bot via Gemini function calling.

Components:
- **`executor.go`**: tool registry and dispatcher. Holds function declarations for all 49 tools, dispatches calls by name, manages file attachments from Slack messages
- **`google_writer.go`**: Google Drive write operations using the Drive API v3. `CreateDoc()`, `CreateFolder()`, `UploadFile()`, `DeleteFile()`, `RenameFile()`, `UpdateDocContent()`. Default folder: shared drive root
- **`notion_writer.go`**: Notion write operations via REST API. `CreatePage()` creates pages with title + content blocks; `AppendToPage()` adds content to existing pages. Supports heading, list, and paragraph block types with Notion's 2000-char rich_text limit

The executor is wired to the bot handler in `main.go` after all connectors are initialized. It requires the Google Drive service (from the Google connector) and/or the Notion API key.

### `internal/kbrepo`: Markdown KB repo reader

Provides hierarchical access to the markdown-based knowledge repository using a two-stage approach:

1. **Index layer** (always loaded): `indexes/*.md` files (topics, keywords, people, weekly summaries) plus source/channel README files
2. **Detail layer** (loaded on demand): the highest-scoring markdown files for the user's query

How `BuildContext(query)` works:
1. Runs `git pull --rebase` (rate-limited to once per 30 seconds)
2. Loads all index files
3. Expands the query into weighted terms: whitespace tokens and synonyms at full weight, plus Hangul fragments (2 to 4 characters) of those tokens at reduced weight
4. Splits each index into sections (by `##` headers) and scores sections by IDF-weighted term matches, with a heading boost
5. Extracts markdown links (`](path.md)`) from high-scoring sections and credits the linked detail files
6. Also scores every detail file directly, by both its path and its body
7. Applies a recency boost to files whose path carries a recent date
8. Loads the top 15 highest-scoring detail files
9. Fits both layers into a 400 KB budget, with 30% reserved for the detail layer
10. Returns formatted context string combining indexes + relevant details

Detail bodies are cached (lowercased, in memory) for the same 30 seconds as the
index cache and invalidated on a successful `git pull`.

> **Why the detail layer gets a reserved share.** The index layer is always
> included and grows with every channel added: 44 channel READMEs put it past
> 200 KB on its own. Rendering indexes first and cutting the tail to fit a
> budget therefore discards the whole detail layer, which is the part selected
> because it answers this particular question. The reader sizes the detail
> layer first and gives the index layer what remains; `internal/bot` keeps its
> own cap only as a backstop, at or above the reader's budget.

> **Why bodies are scored.** The index layer only ever links a
> small slice of the repo, so scoring index sections and file paths alone leaves
> any fact that lives in the body of an unlinked document unreachable, no
> matter how exactly the query names it. Korean fragment matching is the other
> half: Korean glues particles onto nouns and compounds nouns without spaces, so
> a query eojeol ("대표전화번호가") shares no whole token with the text that
> answers it ("대표번호를").

### `internal/gemini`: Gemini API client

Wraps the Google Gemini API for two use cases:

1. **Text generation**: for bot responses
   - Takes a prompt with KB context + user question
   - Calls Gemini with configurable thinking budget (none/low/medium/high)
   - Buffers complete response including thinking output

2. **Vision**: for image and PDF description
   - Accepts image bytes or PDF file path
   - Calls Gemini vision API
   - Returns text description of content

Handles:
- Rate limiting (respects 429 responses)
- Timeout handling (120-second default, configurable via SetTimeout)
- Error wrapping with context
- Google Search / Function Calling mutual exclusion (Gemini API does not allow combining them in the same request; function calling takes priority)

### `internal/extractor`: Content extraction

Extracts text from files during ingestion.

Supported formats:

| Format | Extractor | Output |
|--------|-----------|--------|
| PDF | Pure-Go PDF parser (text layer) | Extracted text |
| Images (PNG, JPG, GIF, WEBP) | Gemini vision | Image description |
| DOCX | ZIP + XML parser | Extracted text from all paragraphs |
| XLSX | ZIP + XML parser | All cell values (with row/col context) |
| PPTX | ZIP + XML parser | All slide text |
| Text, CSV, JSON | Direct read | Raw content |
| Web URLs | Readability algorithm | Article text + title |

Extracted content is:
- Appended to the document's main `Content` field
- Indexed into FTS5 for full-text search
- Stored with source attribution (e.g., "PDF: filename.pdf")

### `cmd/xylolabs-kb`: Entry point

`main.go` responsibilities:
1. Read all environment variables
2. Open `kb.Storage` (SQLite)
3. Instantiate enabled connectors, passing them the storage handle
4. If `GEMINI_API_KEY` or `LLM_API_KEY` is set, initialize the LLM client and set up a bot handler for each enabled platform whose bot user lookup succeeds
5. Start the HTTP API server
6. Start the Worker scheduler
7. Call `connector.Start(done)` on each enabled connector
8. Block on SIGINT/SIGTERM
9. On signal: close `done`, call `connector.Stop()` on each, close storage

### `cmd/kb-gen`: KB generation tool

Standalone CLI tool that uses Gemini to transform raw documents into structured markdown for the knowledge base repository.

Responsibilities:
1. Read raw documents JSON (exported from the Go worker API)
2. Group documents into batches (Slack: by channel+date)
3. Build prompts with curation instructions from CLAUDE.md
4. Call Gemini API with configurable model and thinking level
5. Parse `===FILE: path===...===ENDFILE===` blocks from responses
6. Write markdown files to the KB repo directory
7. Update `_meta/sync-state.json` and `_meta/document-map.json`

Configurable via CLI flags or environment variables (`KB_GEN_MODEL`, `KB_GEN_THINKING`, `KB_GEN_API_KEY`).

### `scripts/`: Deployment and KB generation scripts

| Script | Purpose |
|--------|---------|
| `deploy.sh` | Build ARM64 binaries, upload to the AWS server, restart systemd service, verify health |
| `generate-kb.sh` | Incremental KB generation: fetch new documents from API, process with Gemini (kb-gen), fall back to Claude CLI when kb-gen fails, commit + push to KB repo |
| `regenerate-kb.sh` | Full rebuild: reset sync state to epoch, run generate-kb.sh iteratively (up to 10 passes) |

The `generate-kb.sh` script is scheduled as a cron job (every 6 hours) and `regenerate-kb.sh` runs weekly (Sunday 3 AM).

---

## Data Flow

### Real-time Slack message ingestion

```
Slack platform
    │
    │  WebSocket event (Socket Mode)
    ▼
internal/slack Connector.Start() goroutine
    │
    │  parse event → build kb.Document
    ▼
internal/kb Engine.Index(doc)
    │
    │  set id and indexed_at, normalize channel
    ▼
Storage.UpsertDocument(doc)
    │
    ├── INSERT INTO documents ... ON CONFLICT(id) DO UPDATE ...
    └── triggers keep fts_documents in sync
    │
    ▼
(optional) Attachment URLs in message
    │
    └── Storage.UpsertAttachment(att)
        (metadata row only: the file itself is not stored)
```

### Periodic Google/Notion sync

```
internal/worker Scheduler (ticker fires)
    │
    ▼
connector.Sync(ctx)
    │
    ├── Storage.GetSyncState(source) → cursor (Notion never calls it)
    │
    ├── External API call (paginated, rate-limited)
    │       ├── page 1 → []Document → Engine.Index × N
    │       ├── page 2 → ...
    │       └── page N → ...
    │
    └── Storage.SetSyncState(newCursor) (Notion saves only the sync time and a page count)
```

### Search query

```
HTTP GET /api/v1/search?q=...&source=slack&limit=20
    │
    ▼
internal/api handler
    │
    ├── parse query params → kb.SearchQuery
    │
    ▼
Storage.Search(query)
    │
    ├── SELECT ... FROM fts_documents WHERE fts_documents MATCH ?
    │     ORDER BY bm25(fts_documents, 5.0, 1.0, 2.0, 2.0) + recency bonus LIMIT ? OFFSET ?
    │
    └── JOIN documents ON documents.rowid = fts_documents.rowid
    │
    ▼
[]kb.SearchResult (with Score, Snippet)
    │
    ▼
JSON response
```

### Slack bot mention or DM

```
Slack platform
    │
    │  WebSocket event (Socket Mode)
    │  event type: message (an @mention, a DM or a thread reply)
    ▼
internal/slack Connector
    │
    ├── (message.im) Check IM accessibility cache → drop if not a participant
    └── Forward to bot handler
    │
    ▼
internal/bot Handler
    │
    ├── Parse message text → question
    ├── Extract attachments (images, PDFs)
    ├── Check thread tracking (dual cache + API fallback)
    │
    ▼
internal/kbrepo Reader
    │
    ├── git pull --rebase (rate-limited)
    ├── Load index files (indexes/*.md, READMEs)
    ├── Expand query into weighted terms (+ Hangul fragments)
    ├── Score index sections, detail paths, and detail bodies
    ├── Load top 15 relevant detail files
    │
    ▼
Build Gemini prompt
    │
    ├── System prompt (built-in, English default, Slack mrkdwn format)
    ├── KB indexes + relevant details as context
    ├── Thread history (up to 20 prior messages)
    ├── Append attachment images
    ├── Append user question
    │
    ▼
internal/gemini Client
    │
    └── Call Gemini API (with function declarations + toolConfig)
        ├── POST https://generativelanguage.googleapis.com/...
        ├── Thinking level: low
        │
        ▼
    Gemini response
    │
    ├── Text response (no function calls) → continue to post
    │
    └── Function call(s) returned:
            │
            ▼
        internal/tools ToolExecutor.Execute()
            │
            ├── create_google_doc → GoogleWriter.CreateDoc()
            ├── upload_to_drive → GoogleWriter.UploadFile()
            ├── create_notion_page → NotionWriter.CreatePage()
            ├── update_notion_page → NotionWriter.AppendToPage()
            │
            ▼
        Append tool call + results to conversation
            │
            └── Re-call Gemini with results (up to 13 rounds)
                    │
                    ├── Final text response
                    │
                    └── Still tool-calling at the limit
                            │
                            └── One forced Gemini call with Tools=nil
                                to collapse the loop into a text answer
    │
    ├── Extract LEARN blocks → kbReader.SaveFact() (async)
    ├── Strip LEARN / REACT blocks from visible reply
    ├── Convert Markdown → Slack mrkdwn
    ├── Cap total at 10,000 chars, split into 3,000-char Block Kit sections
    │
    ▼
Post reply directly (if the text is empty after stripping: no post when a reaction or generated file goes out instead, otherwise a fallback message in LANGUAGE)
    │
    ├── chat.postMessage API call
    ├── Track thread in positive cache
    └── (if @mention) post in thread / (if DM) post in DM channel
```

### File attachment extraction during ingestion

```
Connector receives document with attachments
    │
    ├── Document.Attachments[0].SourceURL
    ├── Document.Attachments[0].MimeType
    │
    ▼
Download the file into memory (the file is not stored)
    │
    ▼
(optional) Content extraction
    │
    ├── Determine file type from MIME type or extension
    │
    ▼
internal/extractor ExtractFromBytes(data, mimeType, filename)
    │
    ├── (if PDF) → PDF text extraction → extracted_text
    ├── (if image) → Gemini vision → description → extracted_text
    ├── (if DOCX/XLSX/PPTX) → ZIP + XML → extracted_text
    ├── (if text/CSV/JSON) → direct read → extracted_text
    │
    ▼
Append to document
    │
    ├── Document.Content += "\n\n---\nAttached: " + filename + "\n" + extracted_text
    │
    ▼
Storage.UpsertDocument(doc)
    │
    ├── INSERT INTO documents ... ON CONFLICT(id) DO UPDATE ...
    └── triggers keep fts_documents in sync
        (FTS5 now indexes both original + extracted content)
```

---

## Storage Schema

```sql
-- Primary document store
CREATE TABLE IF NOT EXISTS documents (
    id           TEXT PRIMARY KEY,
    source       TEXT NOT NULL,
    source_id    TEXT NOT NULL,
    parent_id    TEXT,
    title        TEXT,
    content      TEXT,
    content_type TEXT,
    author       TEXT,
    author_email TEXT,
    channel      TEXT,
    workspace    TEXT,
    url          TEXT,
    timestamp    DATETIME,
    updated_at   DATETIME,
    indexed_at   DATETIME NOT NULL DEFAULT (datetime('now')),
    metadata     TEXT  -- JSON
);

CREATE UNIQUE INDEX IF NOT EXISTS idx_documents_source_id
    ON documents(source, source_id);

-- FTS5 virtual table for full-text search
CREATE VIRTUAL TABLE IF NOT EXISTS fts_documents USING fts5(
    title,
    content,
    author,
    channel,
    content='documents',
    content_rowid='rowid',
    tokenize='porter unicode61'
);

-- Triggers to keep FTS5 in sync
CREATE TRIGGER IF NOT EXISTS documents_ai AFTER INSERT ON documents BEGIN
    INSERT INTO fts_documents(rowid, title, content, author, channel)
        VALUES (new.rowid, new.title, new.content, new.author, new.channel);
END;

CREATE TRIGGER IF NOT EXISTS documents_au AFTER UPDATE ON documents BEGIN
    INSERT INTO fts_documents(fts_documents, rowid, title, content, author, channel)
        VALUES ('delete', old.rowid, old.title, old.content, old.author, old.channel);
    INSERT INTO fts_documents(rowid, title, content, author, channel)
        VALUES (new.rowid, new.title, new.content, new.author, new.channel);
END;

CREATE TRIGGER IF NOT EXISTS documents_ad AFTER DELETE ON documents BEGIN
    INSERT INTO fts_documents(fts_documents, rowid, title, content, author, channel)
        VALUES ('delete', old.rowid, old.title, old.content, old.author, old.channel);
END;

-- Attachments
CREATE TABLE IF NOT EXISTS attachments (
    id            TEXT PRIMARY KEY,
    document_id   TEXT NOT NULL REFERENCES documents(id) ON DELETE CASCADE,
    filename      TEXT,
    mime_type     TEXT,
    size          INTEGER,
    source_url    TEXT,
    local_path    TEXT,
    downloaded_at DATETIME
);

-- Sync cursors per source
CREATE TABLE IF NOT EXISTS sync_state (
    source       TEXT PRIMARY KEY,
    last_sync_at DATETIME,
    cursor       TEXT,
    metadata     TEXT  -- JSON
);
```

---

## Sync Strategy

### Incremental sync

Slack, Google and Discord sync incrementally from a stored cursor. Notion keeps no cursor and reads all of its pages on every pass:

| Source | Cursor type | How used |
|--------|------------|----------|
| Slack | Unix timestamp string (e.g., `"1733058720.000000"`) | Passed as `oldest` parameter to `conversations.history` |
| Discord | Message ID (a snowflake string) | Passed as the `afterID` argument of `ChannelMessages` for each text channel; each pass stores the newest message ID it saw |
| Google | Drive Changes page token | Passed to `changes.list` to get only new changes |
| Notion | None | Each pass walks the pages under every `NOTION_ROOT_PAGES` entry; with no root pages set, it lists all accessible pages through the Search API, with no time filter |

The cursor is stored in `sync_state.cursor` and updated atomically after a successful sync pass.

### Full re-index

A full re-index can be triggered by clearing the `sync_state` row for a source (or setting `cursor` to empty string). The next sync pass will fetch all content from the beginning. This is useful after schema changes or data corruption.

### Upsert semantics

`UpsertDocument` runs a single `INSERT ... ON CONFLICT(id) DO UPDATE` statement. A document is identified by `id`, which `Engine.Index` derives from `(source, source_id)` when the document has none. If the same source document is encountered again (e.g., an edited Slack message), the existing row is updated in place, keeping its `id`, `source` and `timestamp`, and the FTS5 index is updated via triggers.

---

## Error Handling Patterns

### Connector errors

Sync errors do not crash the service. The worker scheduler logs a failed sync at `WARN` level (`job failed`, then `scheduled job run failed`, or `initial job run failed` for the run at startup), and the Google connector also logs `drive list files failed` at `ERROR` first when a full-sync file listing fails. The scheduler continues to fire on the next interval, so a transient API outage does not require a process restart.

```go
// internal/worker/scheduler.go, executeJob: job.Fn is the connector's Sync(ctx)
err := job.Fn(ctx)
// ... updates LastRun, Duration, RunCount and ErrCount
if err != nil {
    s.logger.Warn("job failed", "name", job.Name, "duration", job.Duration, "error", err)
}

// internal/worker/scheduler.go, runJob: the ticker fires again at the next interval
if err := s.executeJob(execCtx, job); err != nil {
    s.logger.Warn("scheduled job run failed", "name", job.Name, "error", err)
}
```

### Storage errors

Storage errors during upsert are returned to the connector as wrapped errors. The connector logs them and continues processing the remaining items in the batch (best-effort indexing).

### Attachment download errors

The Slack and Discord connectors download attachment bytes into memory only to extract text, and keep no copy. A file that cannot be downloaded or extracted is skipped. The document and its `Attachment` record are still written, and `LocalPath` is always empty.

### Shutdown errors

`Stop()` errors from connectors are logged but do not block shutdown. The process exits after all connectors' `Stop()` methods return (or a shutdown timeout elapses).

---

## Rate Limiting Strategy

Each connector maintains its own rate limiter:

| Source | Default rate | Mechanism |
|--------|-------------|-----------|
| Slack | 1 req/sec (Tier 3 methods) | `golang.org/x/time/rate` token bucket |
| Google Drive/Docs/Sheets | 10 req/sec | Token bucket |
| Notion | 3 req/sec | Token bucket |

Only the Gemini client (`internal/gemini/client.go`) reads the `Retry-After` header, and its retry loop never applies the value: on a `429` or 5xx response it makes up to three attempts and waits 1 s, then 2 s, between them. The Slack, Google and Notion connectors have no `Retry-After` handling of their own; each waits on a local rate limiter before its calls.
