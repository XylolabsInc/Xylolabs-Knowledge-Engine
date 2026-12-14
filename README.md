<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/XylolabsInc/dx-open-runtime/main/assets/xylolabs-lockup-dark.svg">
    <img src="https://raw.githubusercontent.com/XylolabsInc/dx-open-runtime/main/assets/xylolabs-lockup.svg" alt="Xylolabs" width="360">
  </picture>
</p>

<h1 align="center">Xylolabs Knowledge Engine</h1>

<p align="center"><b>Team chat and documents in one searchable knowledge base</b></p>

<p align="center">
  <img alt="Slack: ingest + bot" src="https://img.shields.io/badge/Slack-ingest%20%2B%20bot-41B9B9">
  <img alt="Discord: ingest + bot" src="https://img.shields.io/badge/Discord-ingest%20%2B%20bot-41B9B9">
  <img alt="Google Workspace: ingest" src="https://img.shields.io/badge/Google%20Workspace-ingest-41B9B9">
  <img alt="Notion: ingest" src="https://img.shields.io/badge/Notion-ingest-41B9B9">
  <img alt="REST API: supported" src="https://img.shields.io/badge/REST%20API-supported-41B9B9">
  <br>
  <img alt="Go 1.26+" src="https://img.shields.io/badge/Go-1.26%2B-00ADD8?logo=go&amp;logoColor=white">
  <img alt="SQLite FTS5" src="https://img.shields.io/badge/SQLite-FTS5-003B57?logo=sqlite&amp;logoColor=white">
  <img alt="Gemini API" src="https://img.shields.io/badge/Gemini-API-8E75B2?logo=googlegemini&amp;logoColor=white">
  <img alt="Docker: Dockerfile + Compose" src="https://img.shields.io/badge/Docker-Dockerfile%20%2B%20Compose-2496ED?logo=docker&amp;logoColor=white">
  <img alt="License: Apache-2.0" src="https://img.shields.io/badge/license-Apache--2.0-555555">
</p>

[Build](https://github.com/XylolabsInc/Xylolabs-Knowledge-Engine/actions/workflows/ci.yml)

An always-on service that ingests Slack messages, Discord messages, Google Workspace documents, and Notion pages into a single searchable knowledge base, with chat bots for Slack and Discord that answer questions grounded in your organization's data.

## Features

- **Multi-platform bot interface**: @mention or DM the bot in Slack or Discord to ask questions, create documents, manage spreadsheets, build presentations, and organize files
- **Unified ingestion**: pulls content from Slack (messages, threads, files), Discord (messages, files), Google Workspace (Docs, Sheets, Slides, Calendar, Drive files), and Notion (pages, databases) into one store
- **Full-text search**: SQLite FTS5 index with relevance scoring and snippet extraction across all sources
- **Markdown knowledge repo**: curated knowledge stored as structured markdown in a Git repository; the bot reads indexes hierarchically and fetches only relevant detail files
- **Incremental sync**: cursor-based sync state tracking per source; Slack, Discord, and Google Drive fetch only new or updated content after the first pass
- **Real-time Slack events**: Socket Mode listener for immediate ingestion of new messages without polling
- **Real-time Discord events**: Discord gateway listener for immediate ingestion of new messages
- **Slack auto-join**: the Slack connector joins every public channel that is not archived during each sync, and each newly created public channel when Slack sends `channel_created`; the Discord connector does not join channels
- **Gemini-backed bot**: answers are grounded in the markdown knowledge repo, with function calling support for Google Drive and Notion write operations. Responds in the user's language (English by default)
- **Google Calendar sync**: indexes calendar events (past 90 days to next 90 days) with attendees, location, and description
- **File content extraction**: extracts text from PDFs, images (via Gemini vision), Office documents (DOCX/XLSX/PPTX), and web links during ingestion
- **Attachment management**: records file attachment metadata with MIME type tracking and size accounting
- **Structured metadata**: preserves author, channel/workspace, parent threading, content type, and timestamps
- **REST API**: HTTP endpoints for search, document retrieval, sync status, and statistics
- **Graceful shutdown**: on SIGINT/SIGTERM each shutdown step runs under a time limit, and a sync still running is cut off
- **Zero CGO dependency**: uses `modernc.org/sqlite` (pure Go) for cross-compilation
- **Configurable via environment**: all settings driven by environment variables; no config files required
- **Docker-ready**: multi-stage Dockerfile with non-root user and health check

## Architecture

<p align="center">
  <img src="docs/architecture-diagram.svg" alt="Xylolabs Knowledge Engine Architecture" width="100%"/>
</p>

**Data flow:**

1. Each connector runs on its own goroutine: Slack via Socket Mode and Discord via its gateway (push), Google and Notion via periodic polling
2. Connectors emit `Document` values (with optional `Attachment` slices) to the KB engine
3. The engine calls `Storage.UpsertDocument` which writes to SQLite (temporary raw storage)
4. A separate KB generation process (`kb-gen`) curates raw documents into structured markdown files in the knowledge repo directory; `scripts/generate-kb.sh` then commits and pushes the changes to the Git remote
5. The Slack bot reads the markdown knowledge repo hierarchically, loading indexes first, then only relevant detail files matching the query
6. The REST API layer reads directly from `Storage` for raw document search

## Quickstart for Agents

> Paste this prompt into [Claude Code](https://code.claude.com/), [OpenCode](https://github.com/nicepkg/opencode), [Codex](https://github.com/openai/codex), or any AI coding agent.

```
Set up Xylolabs Knowledge Engine from https://github.com/xylolabsinc/Xylolabs-Knowledge-Engine

1. Clone the repo and cd into it
2. Copy .env.example to .env
3. Ask me for the following credentials (do NOT make up placeholder values):
   - SLACK_BOT_TOKEN (xoxb-...)
   - SLACK_APP_TOKEN (xapp-...)
   - GOOGLE_CREDENTIALS_FILE path (OAuth2 or service account JSON)
   - NOTION_API_KEY (ntn_...)
   - DISCORD_BOT_TOKEN (bot token from Discord Developer Portal)
   - DISCORD_GUILD_ID (server ID)
   - GEMINI_API_KEY
4. Fill in .env with the values I provide. Leave unconfigured connectors empty — they auto-disable.
5. Run `make build` to compile (requires Go 1.26+, no CGO needed)
6. Run `make run` to start the service
7. Verify: curl http://localhost:8080/health should return {"checks":{"database":"ok"},"status":"ok","time":"..."}

The Slack bot is the main interface. Once running, @mention the bot in Slack to ask questions.
For Google Workspace with OAuth2 credentials, also ask me for a token file and set GOOGLE_TOKEN_FILE to its path. The service has no consent flow and only reads that file. A service account key needs no token file.
For Docker deployment: `make docker` instead of steps 5-6.
Read docs/datasource-setup-guide.md for detailed credential setup per provider.
```

## Slowstart for Humans

### Prerequisites

| Requirement | Version |
|-------------|---------|
| Go | 1.26+ |
| SQLite (via `modernc.org/sqlite`) | bundled, no system install needed |
| Docker & Docker Compose | optional, for containerized deployment |

### 1. Clone & Configure

```bash
git clone https://github.com/xylolabsinc/Xylolabs-Knowledge-Engine.git
cd Xylolabs-Knowledge-Engine

cp .env.example .env
```

### 2. Add Credentials

Open `.env` and fill in the credentials for the connectors you want to enable. Connectors auto-enable when credentials are present (no flags needed).

| Connector | Required Credentials | Setup Guide |
|-----------|---------------------|-------------|
| **Slack** | `SLACK_BOT_TOKEN`, `SLACK_APP_TOKEN` | [Slack setup](docs/datasource-setup-guide.md) |
| **Discord** | `DISCORD_BOT_TOKEN`, `DISCORD_GUILD_ID` | [Discord setup](docs/datasource-setup-guide.md#4-discord-setup) |
| **Google Workspace** | `GOOGLE_CREDENTIALS_FILE` (a service account key, or OAuth2 client JSON plus a token file at `GOOGLE_TOKEN_FILE`) | [Google setup](docs/datasource-setup-guide.md) |
| **Notion** | `NOTION_API_KEY` | [Notion setup](docs/datasource-setup-guide.md) |
| **Gemini AI** (for bot) | `GEMINI_API_KEY` | [Google AI Studio](https://aistudio.google.com/) |

### 3. Build & Run

```bash
# Native
make build
make run

# Or with Docker
make docker
```

### 4. Verify

```bash
curl http://localhost:8080/health
# {"checks":{"database":"ok"},"status":"ok","time":"..."}
```

### 5. Talk to the Bot

The **Slack bot is the main interface**. @mention it in any channel or send it a DM to ask questions about your organization's knowledge.

## Configuration

All configuration is via environment variables. Copy `.env.example` to `.env`.

Connectors are auto-enabled based on credential presence: there are no `SLACK_ENABLED`, `GOOGLE_ENABLED`, `NOTION_ENABLED` or `DISCORD_ENABLED` flags. The only `*_ENABLED` setting the service reads is `DAOUOFFICE_ENABLED`; the DaouOffice plugin also needs a running bot and a valid `PLUGIN_SECRET_KEY` (see [Plugins](#plugins)).

### General

| Variable | Description | Default |
|----------|-------------|---------|
| `LOG_LEVEL` | Log verbosity: `debug`, `info`, `warn`, `error` | `info` |
| `DB_PATH` | Path to the SQLite database file | `xylolabs-kb.db` |
| `ATTACHMENT_PATH` | Read at startup but not used; nothing is written to it | `attachments` |
| `KB_REPO_DIR` | Path to the markdown knowledge base Git repository | none |
| `LANGUAGE` | Language of the bot's two fixed fallback messages (empty reply, failed file upload): `ko` for Korean, anything else English | `en` |
| `TIMEZONE` | IANA timezone used for date handling in bot replies | `Asia/Seoul` |
| `SYSTEM_PROMPT_FILE` | Path to a file overriding the built-in bot system prompt | none (built-in) |

### API Server

| Variable | Description | Default |
|----------|-------------|---------|
| `API_HOST` | Interface to bind the HTTP server | `0.0.0.0` |
| `API_PORT` | Port for the HTTP REST API | `8080` |

### Google Workspace

| Variable | Description | Default |
|----------|-------------|---------|
| `GOOGLE_IMPERSONATE_EMAIL` | Workspace user the Calendar, Tasks and Gmail clients impersonate via domain-wide delegation (service account credentials only). Also the sender of `send_email`, which fails when this is empty, whatever the credential type | none |
| `GOOGLE_DEFAULT_CALENDAR_ID` | Calendar the bot reads and writes events against | none |

### Slack

| Variable | Description | Default |
|----------|-------------|---------|
| `SLACK_BOT_TOKEN` | Bot User OAuth Token (`xoxb-...`) | none |
| `SLACK_APP_TOKEN` | App-Level Token for Socket Mode (`xapp-...`) | none |
| `SLACK_SIGNING_SECRET` | Read from the environment but not used by the service | none |
| `SLACK_SYNC_INTERVAL` | How often to run a full sync pass | `1h` |

Slack is auto-enabled when both `SLACK_BOT_TOKEN` and `SLACK_APP_TOKEN` are set.

`.env.example` sets `SLACK_SYNC_INTERVAL=60s`; the code default is `1h`.

### Discord

| Variable | Description | Default |
|----------|-------------|---------|
| `DISCORD_BOT_TOKEN` | Discord Bot Token from Developer Portal | none |
| `DISCORD_GUILD_ID` | Discord Server (Guild) ID | none |
| `DISCORD_SYNC_INTERVAL` | How often to run a full sync pass | `5m` |

Discord is auto-enabled when both `DISCORD_BOT_TOKEN` and `DISCORD_GUILD_ID` are set.

The **MESSAGE_CONTENT** privileged gateway intent must be enabled in the [Discord Developer Portal](https://discord.com/developers/applications) for the bot to read message text.

### Google Workspace

| Variable | Description | Default |
|----------|-------------|---------|
| `GOOGLE_CREDENTIALS_FILE` | Path to OAuth2 or service account key JSON | `credentials.json` |
| `GOOGLE_TOKEN_FILE` | Path to the OAuth2 token file | `token.json` |
| `GOOGLE_SYNC_INTERVAL` | How often to poll for changes | `15m` |
| `GOOGLE_DRIVE_FOLDERS` | Comma-separated Drive folder IDs to index (empty = all accessible) | none |
| `GOOGLE_SCOPES` | Comma-separated OAuth scopes the connector requests; replaces the defaults | `drive`, `documents`, `spreadsheets`, `presentations`, `calendar`, `tasks`, `gmail.send` (each under `https://www.googleapis.com/auth/`) |

Google is auto-enabled when `GOOGLE_CREDENTIALS_FILE` exists on disk.

### Notion

| Variable | Description | Default |
|----------|-------------|---------|
| `NOTION_API_KEY` | Notion Internal Integration Token (`ntn_...`) | none |
| `NOTION_SYNC_INTERVAL` | How often to poll for changes | `10m` |
| `NOTION_ROOT_PAGES` | Comma-separated root page IDs to index | none |

Notion is auto-enabled when `NOTION_API_KEY` is set.

### Gemini AI

| Variable | Description | Default |
|----------|-------------|---------|
| `GEMINI_API_KEY` | Google Gemini API key for bot responses and image description | none |
| `GEMINI_MODEL` | Gemini model to use | `gemini-4-hydrogen` |
| `GEMINI_PRO_MODEL` | Gemini model for creation/generation tasks in the bot | `gemini-4-hydrogen` |
| `LLM_ENDPOINT` | Full URL of an OpenAI-compatible `chat/completions` endpoint (e.g. `https://openrouter.ai/api/v1/chat/completions`); switches the service off native Gemini when set | none (native Gemini) |
| `LLM_API_KEY` | Bearer key for `LLM_ENDPOINT` | falls back to `GEMINI_API_KEY` |

With `LLM_ENDPOINT` set, use provider-prefixed model IDs in `GEMINI_MODEL`/`GEMINI_PRO_MODEL`/`KB_GEN_MODEL` (e.g. `google/gemini-4-hydrogen` for OpenRouter). Google Search grounding has no OpenAI-compatible equivalent and is silently disabled in this mode.

### Plugins

Plugins connect the bot to other systems through a per-person account and a human approval step. See [docs/slack-bot.md](docs/slack-bot.md#connected-systems-plugins).

| Variable | Description | Default |
|----------|-------------|---------|
| `PLUGIN_SECRET_KEY` | base64 of 32 random bytes that seals stored plugin credentials (`openssl rand -base64 32`); without it, plugins that need accounts stay off | none |
| `DAOUOFFICE_ENABLED` | Start the DaouOffice plugin (`true`/`false`) | `false` |
| `DAOUOFFICE_COMMAND` | Command line that starts the plugin; quoted like a shell command but run without one | `node --disable-warning=ExperimentalWarning plugins/daouoffice/src/server.mjs` |
| `DAOUOFFICE_DATA_DIR` | Plugin database, files, and attachment inbox | `data/plugins/daouoffice` |
| `DAOUOFFICE_CONFIG` | Company rules JSON for the plugin (server only, not committed) | `configs/daouoffice.json` |
| `DAOUOFFICE_LOG_LEVEL` | Plugin log level: `debug`, `info`, `warn`, `error` | `info` |
| `DAOUOFFICE_MAX_CONTEXTS` | Browser contexts the plugin keeps open at once | `2` |
| `DAOUOFFICE_MAX_PARKED` | Idle signed-in sessions the plugin keeps | `6` |

### KB Generation (Go tool: `kb-gen`)

The `kb-gen` CLI tool reads its configuration from flags and environment variables.

| Variable | Description | Default |
|----------|-------------|---------|
| `GEMINI_API_KEY` | API key used by the Go `kb-gen` tool | none |
| `KB_GEN_MODEL` | Gemini model for KB generation | `gemini-4-hydrogen` |
| `KB_GEN_THINKING` | Thinking level: `none`, `low`, `medium`, `high` | `high` |
| `LLM_ENDPOINT` | Full URL of an OpenAI-compatible `chat/completions` endpoint (e.g. `https://openrouter.ai/api/v1/chat/completions`); switches `kb-gen` off native Gemini when set | none (native Gemini) |
| `LLM_API_KEY` | Bearer key for `LLM_ENDPOINT` | falls back to `GEMINI_API_KEY` |

### Scripts

The shell scripts in `scripts/` use their own set of environment variables (not shared with `config.go`).

| Variable | Description | Default |
|----------|-------------|---------|
| `API_BASE` | Go worker API base URL | `http://localhost:8080` |
| `KB_REPO_DIR` | Path to knowledge repo | `/opt/knowledge` |
| `KB_BACKEND` | Processing backend: `gemini` or `claude` | `gemini` |
| `KB_GEN_MODEL` | Gemini model for KB generation | `gemini-4-hydrogen` |
| `KB_GEN_THINKING` | Thinking level: `none`, `low`, `medium`, `high` | `high` |
| `KB_GEN_API_KEY` | API key for KB generation | `$GEMINI_API_KEY` |
| `MAX_DOCS_PER_SOURCE` | Max documents per fetch | `500` |
| `CLAUDE_MODEL` | Claude model for fallback | [Script default](scripts/generate-kb.sh) |
| `SERVER_HOST` | Deploy server's host name for `deploy.sh` (required) | none |

## API Reference

Use the HTTPS hostname configured for the deployment to call the API remotely. The examples in this section use the worker's direct loopback listener at `http://localhost:8080` from the same host.

The knowledge API uses `/api/v1/`. Remote callers need a [login session](#authentication). `GET /health` is available without a session.

### Health Check

```bash
GET /health
```

```bash
curl http://localhost:8080/health
# {"checks":{"database":"ok"},"status":"ok","time":"2025-12-01T09:00:00Z"}
```

### Search

```bash
GET /api/v1/search?q={query}&source={source}&channel={channel}&author={author}&from={RFC3339}&to={RFC3339}&limit={n}&offset={n}
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `q` | string | Full-text search query (required) |
| `source` | string | Filter by source: `slack`, `discord`, `google`, `notion` |
| `channel` | string | Filter by channel or workspace |
| `author` | string | Filter by author name or email |
| `from` | RFC3339 | Filter documents after this timestamp |
| `to` | RFC3339 | Filter documents before this timestamp |
| `limit` | int | Max results (default 20, max 100) |
| `offset` | int | Pagination offset |

```bash
curl "http://localhost:8080/api/v1/search?q=deployment+runbook&source=notion&limit=5"
```

```json
{
  "query": "deployment runbook",
  "results": [
    {
      "id": "6dabf1123c5639f9150377b4cbc7c25e",
      "source": "notion",
      "title": "Deployment Runbook",
      "snippet": "...the <b>deployment runbook</b> covers all production steps...",
      "content_type": "page",
      "author": "alice@example.com",
      "channel": "",
      "url": "https://notion.so/...",
      "timestamp": "2025-11-01T09:00:00Z",
      "score": 4.72
    }
  ],
  "total": 1,
  "limit": 5,
  "offset": 0
}
```

### List Documents

```bash
GET /api/v1/documents?source={source}&since={RFC3339}&limit={n}&offset={n}&order={asc|desc}
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `source` | string | Filter by source: `slack`, `discord`, `google`, `notion` |
| `since` | RFC3339 | Only documents indexed after this timestamp |
| `limit` | int | Max results (default 500, max 1000) |
| `offset` | int | Pagination offset |
| `order` | string | Sort by timestamp: `asc` or `desc` (default `desc`) |

Incremental sync must pass `order=asc`. With `desc`, a page truncated by `limit`
returns the *newest* pending documents, so advancing a sync watermark past them
silently skips every older one.

Used by `kb-gen` to export raw documents for knowledge base generation.

### Get Document

```bash
GET /api/v1/documents/{id}
```

```bash
curl http://localhost:8080/api/v1/documents/6dabf1123c5639f9150377b4cbc7c25e
```

### Sources

```bash
GET /api/v1/sources
```

Returns status information for each configured sync source.

```bash
curl http://localhost:8080/api/v1/sources
```

```json
{
  "sources": [
    {
      "name": "slack",
      "interval": "1h0m0s",
      "last_run": "2025-12-01T14:32:00Z",
      "run_count": 42,
      "err_count": 0,
      "last_sync": "2025-12-01T14:32:00Z",
      "cursor": "1733058720.000000"
    }
  ]
}
```

### Trigger Manual Sync

```bash
POST /api/v1/sync/{source}
```

Forces an immediate sync pass for the given source (`slack`, `discord`, `google`, `notion`). Returns HTTP 202 Accepted.

```bash
curl -X POST http://localhost:8080/api/v1/sync/notion
# {"status":"sync triggered","source":"notion"}
```

### Statistics

```bash
GET /api/v1/stats
```

```bash
curl http://localhost:8080/api/v1/stats
```

```json
{
  "total_documents": 18420,
  "documents_by_source": {
    "slack": 15200,
    "google": 1800,
    "notion": 1420
  },
  "documents_by_type": {
    "message": 14900,
    "page": 1420,
    "document": 900,
    "spreadsheet": 900,
    "file": 300
  },
  "total_attachments": 842,
  "attachment_size": 2147483648,
  "last_sync_times": {
    "slack": "2025-12-01T14:32:00Z",
    "notion": "2025-12-01T14:30:00Z",
    "google": "2025-12-01T14:28:00Z"
  }
}
```

## Web Console

The Knowledge Engine includes a built-in web console for monitoring and exploring your knowledge base.

### Features

- **Dashboard**: overview statistics (total document counts, total attachments and their recorded size, sync status for each source)
- **Documents**: directory-style browser to navigate documents organized by source and channel with breadcrumb navigation
- **Search**: full-text search with filters by source, channel, and author
- **Sources** (a section of the Dashboard, not a separate tab): sync status monitoring for Slack, Discord, Google Workspace, and Notion with manual sync triggers
- **Jobs**: view scheduled message jobs
- **Raw Data** (`#tab/index`): tree view of the newest 1,000 documents organized by source and channel, with Slack threads grouped
- **KB**: browser for the markdown knowledge repo (`KB_REPO_DIR`), merged with a source and channel tree of the newest 1,000 stored documents
- **Manual KB**: add, edit, and delete documents with the `manual` source, typed in or uploaded as a file
- **Graph**: graph of the newest 1,000 documents by source, channel, and Slack thread, with a source filter and a toggle for document nodes

### Access

The console is available at:

- **Local development:** `http://localhost:8080/console`
- **Production** `https://kb.example.com/console` with your deployment's hostname

### Authentication

Production enables session authentication through `CONSOLE_USERNAME` and `CONSOLE_PASSWORD`. Keep the production password in the service's private environment file. An empty password disables authentication for local development. Direct loopback requests from the service host can access the API without a session. Requests forwarded through NGINX use session authentication.

1. Send the username and password as JSON fields `username` and `password` to `POST /console/login` over HTTPS.
2. Retain the Secure, HttpOnly `xke_session` cookie. Send it on subsequent API requests. Call `GET /console/auth/check` to check whether the session is valid and retrieve its `csrf_token`.
3. Send the CSRF token in `X-CSRF-Token` for state-changing requests, including `POST /console/logout`.

Sessions expire after 14 days and on service restart. Protected routes return HTTP 401 when the session is missing or invalid.

### URL Routing

The console uses hash-based routing:

| URL | View |
|-----|------|
| `/console#tab/dashboard` | Dashboard with stats |
| `/console#tab/search` | Full-text search |
| `/console#docs/slack` | Browse all Slack documents |
| `/console#docs/slack/general` | Browse documents in #general channel |
| `/console#docs/google/drive` | Browse Google Drive documents |
| `/console#doc/{id}` | View specific document details |
| `/console#tab/kb` | Knowledge base browser |
| `/console#tab/manual` | Manual document list |
| `/console#tab/graph` | Document graph |
| `/console#tab/jobs` | Scheduled jobs view |
| `/console#tab/index` | Raw Data |

### Production Deployment with Nginx

A production nginx configuration is included at `configs/nginx-xylolabs-kb.conf` with:

- **SSL/TLS**: a header comment gives the certbot command for a Let's Encrypt certificate
- **Rate limiting**: protects login endpoints (5 requests/minute) and API (30 requests/second)
- **Security headers**: X-Frame-Options, X-Content-Type-Options

To deploy with nginx, first replace `kb.example.com` in `configs/nginx-xylolabs-kb.conf` with your host name:

```bash
export SERVER_HOST=kb.example.com
./scripts/deploy.sh --with-nginx
```

This will:
1. Build `xylolabs-kb` and `kb-gen` for linux/arm64
2. Upload both binaries, the KB generation scripts, and the systemd unit to the AWS server
3. Restart the service and verify that it is healthy
4. Copy the nginx configuration to `/etc/nginx/sites-available/`
5. Enable the site and reload nginx

## Chat Bot

The Knowledge Engine provides chat bots for **Slack** and **Discord**. When `GEMINI_API_KEY` or `LLM_API_KEY` is set and the respective platform is enabled, the bot can respond to:

- **@mentions**: mention the bot in any channel and ask a question
- **Direct messages**: send the bot a DM
- **Thread replies**: once the bot responds in a thread, subsequent messages are handled without an @mention

### Platform-Specific Formatting

| Feature | Slack | Discord |
|---------|-------|---------|
| Bold | `*bold*` (mrkdwn) | `**bold**` (Markdown) |
| Links | `<url\|text>` (mrkdwn) | `[text](url)` (Markdown) |
| Headers | `*Header*` (bold) | `## Header` (native) |
| Message limit | 10,000 chars total, split into 3,000-char Block Kit sections | 2,000 chars/message |
| Reactions | Native Slack emoji | Unicode emoji mapping |
| File upload | `files:write` scope | Direct CDN upload |

The bot:
1. Extracts the question from the message
2. Pulls the latest markdown knowledge repo (`git pull`)
3. Loads index files (topics, keywords, people, weekly summaries)
4. Finds relevant detail files via keyword matching in index sections
5. Builds context from indexes + top 15 relevant detail files
6. Calls Gemini API with the context + question + any attached images/PDFs
7. Replies in the same thread
8. Responds in the user's language (English by default)

### Additional Bot Capabilities

- **Tool calling (function calling)**: 49 tools for Google Workspace, Notion, scheduling, search, screenshots, file attachments, and cross-channel messaging via Gemini function calling:
  - **Google Drive:** `search_drive`, `get_drive_file_info`, `create_drive_folder`, `upload_to_drive`, `delete_drive_file`, `rename_drive_file`, `move_drive_file`, `copy_drive_file`, `list_drive_folder`, `share_drive_file`, `export_as_pdf`
  - **Google Docs:** `create_google_doc`, `read_google_doc`, `edit_google_doc`, `append_to_google_doc`
  - **Google Sheets:** `read_google_sheet`, `create_google_sheet`, `edit_google_sheet`, `append_google_sheet`, `get_sheet_metadata`, `clear_google_sheet`, `add_sheet_tab`
  - **Google Slides:** `read_google_slides`, `create_google_slides`, `add_slide`, `delete_slide`
  - **Google Calendar:** `create_calendar_event`, `edit_calendar_event`, `delete_calendar_event`, `list_calendar_events`, `add_event_attendees`, `list_calendars`
  - **Google Tasks:** `create_task`, `edit_task`, `delete_task`, `list_tasks`, `list_task_lists`
  - **Gmail:** `send_email`
  - **Notion:** `create_notion_page`, `update_notion_page`
  - **Scheduling:** `schedule_message`, `create_recurring_job`, `list_scheduled_jobs`, `cancel_scheduled_job`
  - **Other:** `search_knowledge_base`, `read_knowledge_base_document`, `screenshot_url`, `attach_file` (send a generated text file such as `.ics` or `.csv`), `send_message`
- **Multi-turn conversations**: up to 20 prior messages from the thread are included as context
- **Bidirectional learning**: when users share factual information, the bot can save it to the knowledge repo via LEARN blocks
- **Business document lookup**: the system prompt tells the bot to give exact values for business registration numbers, corporate registration numbers, representative names, etc., with a link to the original document when available
- **Reply length**: capped at 10,000 characters total, split into 3,000-character Slack Block Kit sections at paragraph or line boundaries
- **DM event filtering (Slack)**: the connector only routes DM events for channels the bot is a participant in, so misdelivered `message.im` events from unrelated DMs are dropped before any Gemini call
- **Empty-response guard**: if the model's reply is empty after stripping `===LEARN===` / `===REACT===` metadata, the bot does not post the empty body (Slack drops empty Block Kit messages silently) and still applies the requested emoji reaction

### Required Additional Slack Bot Scopes

| Scope | Purpose |
|-------|---------|
| `chat:write` | Post replies to channels |
| `files:read` | Read file attachments sent to the bot |
| `files:write` | Upload screenshots and files to channels |
| `im:history` | Read DM messages |
| `im:read` | Access DM channels |
| `im:write` | Send DM replies |
| `reactions:write` | Add emoji reactions to messages |

### File Content Extraction

When files are shared in Slack or Discord channels or uploaded to Google Drive, the system extracts text content:

| File Type | Method |
|-----------|--------|
| PDF | Pure-Go text extraction |
| Images (PNG, JPG, etc.) | Gemini vision description |
| DOCX | XML parsing from ZIP archive |
| XLSX | Spreadsheet cell extraction |
| PPTX | Slide text extraction |
| Web URLs | Article extraction (readability) |
| Text files | Direct read |

---

## Data Sources

### Slack

**Required OAuth Bot Token Scopes:**

| Scope | Purpose |
|-------|---------|
| `channels:history` | Read public channel messages |
| `channels:join` | Auto-join public channels |
| `channels:read` | List public channels |
| `groups:history` | Read private channel messages (if invited) |
| `groups:read` | List private channels |
| `files:read` | Download shared files |
| `files:write` | Upload screenshots and files to channels |
| `users:read` | Resolve user display names |
| `users:read.email` | Resolve user emails |

**App-Level Token Scopes (Socket Mode):**

| Scope | Purpose |
|-------|---------|
| `connections:write` | Open WebSocket connections |

**Setup steps:**

1. Go to [api.slack.com/apps](https://api.slack.com/apps) and create a new app
2. Under **OAuth & Permissions**, add all Bot Token Scopes listed above and the scopes under [Required Additional Slack Bot Scopes](#required-additional-slack-bot-scopes)
3. Under **Socket Mode**, enable Socket Mode and generate an App-Level Token with `connections:write`
4. Under **Event Subscriptions**, subscribe to: `message.channels`, `message.groups`, `message.im`, `channel_created`, `channel_rename`
5. Install the app to your workspace and copy the Bot User OAuth Token (`xoxb-...`)
6. Set `SLACK_BOT_TOKEN` and `SLACK_APP_TOKEN` in your `.env`

The Slack connector joins every public channel that is not archived during each sync cycle, and each new public channel in real time through the `channel_created` event.

### Discord

**Required Bot Permissions:**

| Permission | Purpose |
|-----------|---------|
| Send Messages | Post bot replies |
| Read Message History | Historical message sync |
| Add Reactions | Emoji reactions on messages |
| Attach Files | Upload screenshots and files |

**Required Privileged Gateway Intents:**

| Intent | Purpose |
|--------|---------|
| MESSAGE_CONTENT | Read message text content |
| GUILD_MESSAGES | Receive message events in servers |
| DIRECT_MESSAGES | Receive DM events |

**Setup steps:**

1. Go to [Discord Developer Portal](https://discord.com/developers/applications) and create a new application
2. Under **Bot**, create a bot user and copy the **Token** (set as `DISCORD_BOT_TOKEN`)
3. Under **Bot > Privileged Gateway Intents**, enable **MESSAGE CONTENT INTENT**
4. Under **OAuth2 > URL Generator**, select scopes: `bot`, `applications.commands`
5. Select bot permissions: Send Messages, Read Message History, Add Reactions, Attach Files
6. Copy the generated invite URL and open it to add the bot to your server
7. Right-click your server name → Copy Server ID (set as `DISCORD_GUILD_ID`)

> **Tip:** To copy the Server ID, enable Developer Mode in Discord settings (User Settings → App Settings → Advanced → Developer Mode).

### Google Workspace

The connector supports both **OAuth2** (for user-delegated access) and **Service Account** credentials. Domain-wide delegation is optional and applies only to Calendar, Tasks and Gmail.

**Default API scopes** (set `GOOGLE_SCOPES` to a comma-separated list to replace them):

| Scope | Purpose |
|-------|---------|
| `https://www.googleapis.com/auth/drive` | List, read, and write Drive files |
| `https://www.googleapis.com/auth/documents` | Read and write Google Docs content |
| `https://www.googleapis.com/auth/spreadsheets` | Read and write Google Sheets content |
| `https://www.googleapis.com/auth/presentations` | Read and write Google Slides content |
| `https://www.googleapis.com/auth/calendar` | Read and write Google Calendar events |
| `https://www.googleapis.com/auth/tasks` | Read and write Google Tasks |
| `https://www.googleapis.com/auth/gmail.send` | Send email with the `send_email` tool |

**Setup steps (OAuth2):**

1. In [Google Cloud Console](https://console.cloud.google.com), create or select a project
2. Enable the **Google Drive API** and **Google Calendar API** (each sync reads both), plus the **Google Docs**, **Sheets**, **Slides**, **Tasks** and **Gmail** APIs for the bot's tools
3. Under **APIs & Services > Credentials**, create an OAuth 2.0 Client ID (Desktop application)
4. Download the credentials JSON and set `GOOGLE_CREDENTIALS_FILE` to its path
5. Create the OAuth2 token outside the service and save it at `GOOGLE_TOKEN_FILE`. The service only reads that file and has no consent flow

**Setup steps (Service Account):**

1. Create a Service Account under **IAM & Admin > Service Accounts**
2. Optional: to let Calendar, Tasks and Gmail act as one user, grant it domain-wide delegation for `calendar`, `tasks` and `gmail.send` in the Google Workspace Admin Console and set `GOOGLE_IMPERSONATE_EMAIL` (Drive, Docs, Sheets and Slides run as the service account itself)
3. Download the service account key JSON and set `GOOGLE_CREDENTIALS_FILE` to its path
4. Share the Drive folders you want indexed with the `client_email` address in that key (Drive requests run as the service account itself)

### Notion

**Setup steps:**

1. Go to [notion.so/my-integrations](https://www.notion.so/my-integrations) and click **New integration**
2. Give it a name, select your workspace, and set **Capabilities** to read content (also enable insert content and update content if the bot should create or append to Notion pages)
3. Copy the **Internal Integration Token** (`ntn_...`) and set `NOTION_API_KEY`
4. For each page or database you want indexed, open it in Notion, click **...** (top right), go to **Connections**, and add your integration
5. Set `NOTION_ROOT_PAGES` to a comma-separated list of the root page IDs you want crawled

## Storage

xylolabs-kb uses **SQLite** with the **FTS5** extension for full-text search.

### Schema overview

**`documents` table**: primary store for all ingested content

| Column | Type | Description |
|--------|------|-------------|
| `id` | TEXT PRIMARY KEY | 32-character hex ID: the first 16 bytes of the SHA-256 of `source:source_id` |
| `source` | TEXT | `slack`, `discord`, `google`, or `notion` |
| `source_id` | TEXT | Original ID in the source system |
| `parent_id` | TEXT | `source_id` of the parent message, set on Slack and Discord replies only: `<channel_id>-<thread_ts>` (Slack) or `<channel_id>-<message_id>` (Discord) |
| `title` | TEXT | Document title or message preview |
| `content` | TEXT | Full text content |
| `content_type` | TEXT | `message`, `file`, `page`, `document`, `spreadsheet` |
| `author` | TEXT | Display name of author |
| `author_email` | TEXT | Email of author |
| `channel` | TEXT | Channel, folder, or database name |
| `workspace` | TEXT | Workspace or organization name |
| `url` | TEXT | Deep link to original content |
| `timestamp` | DATETIME | Content creation time |
| `updated_at` | DATETIME | Last modification time in source |
| `indexed_at` | DATETIME | When the record was last written |
| `metadata` | TEXT (JSON) | Source-specific extra fields |

**`attachments` table**: file attachments

| Column | Type | Description |
|--------|------|-------------|
| `id` | TEXT PRIMARY KEY | 32-character hex ID: the first 16 bytes of the SHA-256 of `source:source_url`, using the document's `source` |
| `document_id` | TEXT | FK to `documents.id` |
| `filename` | TEXT | Original filename |
| `mime_type` | TEXT | MIME type |
| `size` | INTEGER | File size in bytes |
| `source_url` | TEXT | Original download URL |
| `local_path` | TEXT | Path on local filesystem; always empty, because the indexing pipeline stores no attachment files |
| `downloaded_at` | DATETIME | Download timestamp; always unset, for the same reason |

**`fts_documents` virtual table**: FTS5 index over `title`, `content`, `author` and `channel` with BM25 ranking.

**`sync_state` table**: per-source sync cursors

| Column | Type | Description |
|--------|------|-------------|
| `source` | TEXT PRIMARY KEY | Source identifier |
| `last_sync_at` | DATETIME | Timestamp of last successful sync |
| `cursor` | TEXT | Source-specific pagination cursor |
| `metadata` | TEXT (JSON) | Additional sync metadata |

**`scheduled_jobs` table**: scheduled and recurring message jobs

| Column | Type | Description |
|--------|------|-------------|
| `platform` | TEXT | Target platform: `slack` or `discord` (default: `slack`) |

### FTS5 search capabilities

- BM25 relevance ranking
- Snippet extraction with highlighted match terms
- Phrase queries (`"deployment runbook"`), prefix queries (`runbook*`), and boolean operators (`deployment AND runbook`)
- Column filters: search only `title` or only `content`

> **Prefix queries and stemming.** The index uses the `porter unicode61`
> tokenizer, so prefix queries only behave intuitively for terms the stemmer
> leaves unchanged. `runbook*` matches `runbook`, but `deploy*` matches
> **nothing** even though `deployment` is indexed: Porter rewrites a terminal
> `y` to `i`, so the query looks for the prefix `deploi`. Prefer the whole word
> (`deployment`) over a prefix when in doubt.

> **Malformed queries.** Free-form text is often not valid FTS5: a trailing
> period is enough to raise `fts5: syntax error`. The query is tried
> verbatim first, so all of the syntax above keeps working; only if FTS5
> rejects it, or it matches nothing, is it retried as quoted tokens. Callers
> therefore never see a syntax error.

> **Korean queries.** `unicode61` splits only on non-alphanumerics, and Korean
> attaches its particles directly to the noun: "대표번호를 변경했다" indexes
> the single token `대표번호를`, so a search for `대표번호` matches nothing.
> After the two forms above come up empty, the query is retried once more with
> Korean tokens as phrase-prefix matches (`"대표번호" *`), which finds every
> inflected form of the stem. Compounds are still literal: `대표전화번호` does
> not find `대표번호`, so search the shorter noun when a long compound returns
> nothing.

## Scripts

```
scripts/
├── deploy.sh          # Build + upload + restart on AWS server
├── generate-kb.sh     # Incremental KB generation (cron job)
└── regenerate-kb.sh   # Full KB rebuild (weekly)
```

**`scripts/deploy.sh`**: Builds Go binaries for linux/arm64, uploads to the AWS server, restarts the systemd service, and verifies health. Its Slack deploy-notification changelog translator honors an optional `LLM_MODEL` override, falling back to `GEMINI_MODEL`, when routing translation through `LLM_ENDPOINT`.

Set `SERVER_HOST` to the deploy server's host name before running these commands.

```bash
export SERVER_HOST=kb.example.com

./scripts/deploy.sh              # Build, upload, restart
./scripts/deploy.sh --with-env   # Replace the service environment file
./scripts/deploy.sh --with-cron  # Also install crontab
```

Use the default deployment to retain the server environment. For an approved environment update, keep the production login settings in the file supplied with `--with-env` and verify protected endpoints after the service restarts.

**`scripts/generate-kb.sh`**: Fetches new documents from the Go worker API, invokes `kb-gen` (Gemini) to transform them into structured markdown, and commits and pushes to the knowledge repo. Falls back to Claude Code CLI for a source when `kb-gen` fails on it.
- Runs as a cron job every 6 hours
- Configurable via: `KB_BACKEND`, `KB_GEN_MODEL`, `KB_GEN_THINKING`, `KB_GEN_API_KEY`, `MAX_DOCS_PER_SOURCE`

**`scripts/regenerate-kb.sh`**: full rebuild. Resets sync state to epoch and runs `generate-kb.sh` iteratively (up to 10 times). Scheduled weekly (Sunday 3 AM).

## Docker

### docker-compose.yml

```bash
# Start
docker compose up -d

# View logs
docker compose logs -f xylolabs-kb

# Stop
docker compose down
```

Volumes:
- `kb-data` (Docker-managed named volume) mounted at `/data`: SQLite database (persisted across container restarts)

Log rotation is configured with the `json-file` driver (max-size 50m, max-file 5).

The service exposes port `8080` by default.

The Dockerfile builds for `linux/amd64`. For ARM64 deployments (e.g., AWS Graviton instances), use `scripts/deploy.sh`, which builds for `linux/arm64`.

## Development

### Building

```bash
make build        # produces bin/xylolabs-kb
make run          # build + run
make test         # go test -race ./...
make test-coverage # generate coverage.html
make lint         # go vet + staticcheck
make clean        # remove build artifacts
```

### Running tests

```bash
# All unit tests
go test ./...

# Single package
go test ./internal/storage/...

# With race detector
go test -race ./...

# Integration tests (require live credentials)
go test -tags integration ./...
```

### Project conventions

- All logging via `log/slog`, never `fmt.Println`
- Context propagation on every I/O call
- Error wrapping: `fmt.Errorf("component: action: %w", err)`
- Prepared statements for all SQL queries
- Rate limit every outbound API call
- Table-driven tests

### Adding a new connector

1. Create `internal/{source}/connector.go` implementing `kb.Connector`
2. Add a `Source` constant to `internal/kb/types.go`
3. Wire it up in `cmd/xylolabs-kb/main.go`
4. Add environment variables to `.env.example` and document them in this README

## Project Structure

```
xylolabs-kb/
├── cmd/
│   └── xylolabs-kb/
│       └── main.go          # Entry point — wires connectors, storage, API, worker
│   └── kb-gen/
│       └── main.go          # Gemini-powered KB generation tool
├── internal/
│   ├── kb/
│   │   └── types.go         # Core domain types, Storage interface, Connector interface
│   ├── storage/             # SQLite + FTS5 implementation of kb.Storage
│   ├── slack/               # Slack connector (Socket Mode + periodic sync)
│   ├── discord/             # Discord connector (Gateway + periodic sync)
│   ├── google/              # Google Workspace connector (Drive, Docs, Sheets, Slides, Calendar)
│   ├── notion/              # Notion connector (pages, databases)
│   ├── bot/                 # Platform-agnostic bot handler (Slack + Discord)
│   ├── tools/               # Tool executor for write operations (Google Drive, Notion)
│   ├── kbrepo/              # Hierarchical markdown KB repo reader
│   ├── gemini/              # Gemini API client (with function calling support)
│   ├── extractor/           # Content extraction (PDF, images, office docs, web)
│   ├── attachment/          # File download helper (no package imports it)
│   ├── worker/              # Background sync scheduler
│   ├── config/              # Configuration management
│   └── api/                 # HTTP REST API handlers
├── scripts/
│   ├── deploy.sh            # Deployment automation
│   ├── generate-kb.sh       # Incremental KB generation
│   └── regenerate-kb.sh     # Full KB rebuild
├── configs/
│   └── xylolabs-kb.service  # systemd service file
├── docs/
│   ├── architecture.md      # Detailed architecture documentation
│   ├── slack-bot.md         # Slack bot setup and usage guide
│   └── setup.md             # Step-by-step setup guide
├── data/                    # Runtime data (gitignored)
│   └── xylolabs-kb.db       # SQLite database
├── .env.example             # Template environment configuration
├── .gitignore
├── Dockerfile               # Multi-stage build
├── docker-compose.yml
├── go.mod
├── Makefile
└── README.md
```
