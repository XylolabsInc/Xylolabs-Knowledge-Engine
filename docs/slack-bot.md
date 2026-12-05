# Slack Bot Guide: xylolabs-kb

The Slack bot answers questions about knowledge base content directly in Slack. With Slack enabled, `GEMINI_API_KEY` or `LLM_API_KEY` set, and a successful bot user lookup, the bot listens for @mentions and direct messages, can load context from the KB repo, and uses the configured LLM to generate responses.

---

## Prerequisites

### 1. Gemini API Key

1. Go to [Google AI Studio](https://aistudio.google.com/apikey)
2. Click **Create API Key**
3. Copy the key and set `GEMINI_API_KEY` in your `.env`

### 2. Slack App Setup

The bot requires additional OAuth scopes beyond the standard xylolabs-kb connector scopes.

#### Additional Bot Token Scopes

Add these scopes to your Slack app's **OAuth & Permissions > Bot Token Scopes**:

| Scope | Purpose |
|-------|---------|
| `channels:join` | Auto-join public channels |
| `chat:write` | Post replies to channels and threads |
| `im:history` | Read user DM history |
| `im:read` | Access DM channels |
| `im:write` | Send DM replies and open DMs (plugin connect prompts, private files) |
| `files:read` | Read file content and metadata |
| `files:write` | Upload files the bot produces (screenshots, attachments, plugin previews) |
| `reactions:write` | Add emoji reactions to messages |

#### Event Subscriptions

In **Event Subscriptions**, subscribe to:

| Event | Purpose |
|-------|---------|
| `message.im` | Triggered for DMs to the bot |
| `message.channels` | (already required) Triggered for channel messages |
| `message.groups` | (already required) Triggered for private channel messages |
| `channel_created` | Auto-join newly created public channels |
| `channel_rename` | Update the stored channel name when a channel is renamed |

#### Interactivity & Shortcuts

Turn **Interactivity & Shortcuts** on. Plugin prompts (connect, approve, cancel) use buttons and a modal form, and Slack delivers clicks and form submissions only when interactivity is enabled. In Socket Mode no Request URL is needed: the events arrive over the same socket as messages.

### 3. Environment Configuration

Update your `.env`:

```env
# Gemini AI
GEMINI_API_KEY=your-api-key-here
GEMINI_MODEL=gemini-4-hydrogen

# Knowledge Base Repo (markdown Git repo)
KB_REPO_DIR=/path/to/knowledge-repo

# Slack (existing config, now with bot support; auto-enabled when both tokens are set)
SLACK_BOT_TOKEN=xoxb-...
SLACK_APP_TOKEN=xapp-...
```

`KB_REPO_DIR` is optional. When it is set, it must point to a local clone of the markdown knowledge repository, and the bot runs a rate-limited `git pull` before each query. Without it, the bot loads no repo context and saves no LEARN blocks.

Plugins (for example DaouOffice) are configured separately; see [Connected Systems (Plugins)](#connected-systems-plugins).

---

## How the Bot Works

### Message Flow

```
User mentions bot or sends DM
        │
        ▼
Bot handler receives event
        │
        ├── Extract question from message
        ├── Check for attached files (images, PDFs)
        │
        ▼
Load KB context from markdown repo
        │
        ├── git pull --rebase (rate-limited, 30s gap)
        ├── Load index files (topics, keywords, people, weekly)
        ├── Score index sections by query keywords
        ├── Extract file references from matching sections
        ├── Load top 15 relevant detail files
        │
        ▼
Build Gemini prompt
        │
        ├── System prompt (built-in, English default, replies in the user's language)
        ├── KB indexes + relevant details as context
        ├── Include thread history (up to 20 messages)
        ├── Include attached images if any
        │
        ▼
Call Gemini API
        │
        ├── Send prompt with low thinking level
        ├── Get buffered response
        │
        ▼
Post reply directly in thread
        │
        ├── Extract and save LEARN blocks (async)
        ├── Convert Markdown → Slack mrkdwn
        ├── Truncate to 10,000 chars overall, then split into 3,000-char Block Kit sections
        └── chat.postMessage in thread (for mentions) or DM channel (for DMs)
```

The bot posts the final response directly, without a typing indicator.

### DM Filtering

The bot only processes DM events for channels it is a participant in. Slack occasionally delivers `message.im` events for DMs between other users; replying to those returns `channel_not_found` and the user sees nothing back. To avoid that silent failure:

- At startup and every 10 minutes, the connector calls `conversations.list?types=im` to cache the bot's accessible DM channel IDs.
- On cache miss for an incoming DM event, the connector verifies access via `conversations.info` and caches the positive or negative result (1-hour TTL on the negative cache).
- DM events whose channel is not reachable are dropped before any Gemini call, so no compute is wasted on undeliverable replies.

### Tool Calling (Function Calling)

The bot supports Gemini function calling to perform write operations on Google Drive and Notion. When a user asks the bot to create a document or upload a file, the bot uses Gemini's function calling mechanism, not text-based tool invocation.

#### Available Tools

| Tool | Description | Parameters |
|------|-------------|------------|
| `create_google_doc` | Create a new Google Docs document on Drive | `title` (required), `content` (required), `folder_id` (optional) |
| `create_drive_folder` | Create a folder in Google Drive | `name` (required), `parent_folder_id` (optional) |
| `upload_to_drive` | Upload attached files to Google Drive | `file_name` (optional, empty=all), `folder_id` (optional) |
| `delete_drive_file` | Delete a file or folder from Google Drive | `file_id` (required) |
| `rename_drive_file` | Rename a file or folder in Google Drive | `file_id` (required), `new_name` (required) |
| `edit_google_doc` | Replace content of an existing Google Doc | `file_id` (required), `content` (required) |
| `create_notion_page` | Create a new Notion page | `title` (required), `content` (required), `parent_page_id` (required in practice: an empty value is rejected) |
| `update_notion_page` | Append content to an existing Notion page | `page_id` (required), `content` (required) |

#### Tool Calling Flow

```
User sends message (with optional file attachment)
        │
        ▼
Bot builds Gemini request with function declarations
        │
        ▼
Gemini returns response
        │
        ├── Text response → post reply (normal flow)
        │
        └── Function call(s) → execute tools
                │
                ├── Execute each tool (Google Drive API / Notion API)
                ├── Collect results (URLs, errors)
                ├── Append tool call + results to conversation
                │
                ▼
            Re-call Gemini with tool results (up to 13 rounds)
                │
                ├── Final text response → post reply with result URLs
                │
                └── Still tool-calling at the limit
                        │
                        └── Force one final Gemini call with tools
                            disabled AND an explicit instruction to
                            answer from what was already gathered
```

The tool loop runs at most 13 rounds (`maxToolIterations` is 12 and the loop runs while `i <= maxToolIterations`). Research-style requests
("read this thread and write up the meeting notes") need several
searches and fetches before an answer can be formed; an earlier limit of 6 was
routinely exhausted mid-investigation.

If the model is still emitting function calls at the limit, the handler makes one
final call with the tools list cleared and appends an explicit instruction to
write the answer now from the information already gathered, to state what is
missing if incomplete, and to reply in the user's language. The instruction is
needed because re-sending the request with only `Tools` cleared leaves the model
with nothing to act on (its last turn was a tool call), and it reliably returns
an empty response.

If the final response still comes back empty and the bot has no reaction or
file to send, the handler posts a short fallback message in the configured `LANGUAGE` rather than posting nothing,
because the user cannot tell whether the bot failed or is still working.

#### Tool Usage Guide

- **"올려줘" / "업로드"** → `upload_to_drive`: uploads the original attached file as-is
- **"문서 만들어줘" / "작성해줘"** → `create_google_doc`: creates a new Google Docs document
- **"폴더 만들어줘"** → `create_drive_folder`: creates a folder, can be used before uploading
- **"삭제해줘"** → `delete_drive_file`: deletes a file or folder by ID
- **"이름 바꿔줘"** → `rename_drive_file`: renames a file or folder
- **"내용 수정해줘"** → `edit_google_doc`: replaces content of an existing Doc

#### Setup Requirements

For Google Drive write operations, the Service Account needs a write scope:
- `https://www.googleapis.com/auth/drive` (read-write)

Every Google tool listed under Available Tools goes through the Drive API. Only `read_google_doc` and `append_to_google_doc` call the Docs API, which uses `https://www.googleapis.com/auth/documents` (read-write). The connector requests both scopes by default (`GOOGLE_SCOPES`) and calls both APIs as the service account itself, with no subject. Domain-wide delegation applies only to the Calendar, Tasks and Gmail clients (`GOOGLE_IMPERSONATE_EMAIL`).

For Notion write operations, the integration needs **Insert content** and **Update content** capabilities.

### Thread Continuation

Once the bot replies in a thread, subsequent messages in that thread are handled without an @mention. The bot uses a dual-cache system:

1. **Positive cache**: threads where the bot has already replied (in-memory, no time-based expiration; every 10 minutes, if it holds more than 1,000 threads, half of its entries are dropped)
2. **Negative cache**: threads confirmed not involving the bot (5-minute TTL)
3. **API fallback**: on cache miss, queries Slack API for bot messages in the thread

### Multi-turn Context

For thread conversations, the bot fetches up to 20 prior messages from the thread and includes them as conversation history in the Gemini prompt. Messages are formatted with user/model turn alternation, as the Gemini API requires.

### Bidirectional Learning

When users share factual information (e.g., phone numbers, account details, company facts), the bot can learn and save it to the knowledge base. The system prompt instructs Gemini to output structured `===LEARN: topic===...===ENDLEARN===` blocks when new facts are shared.

These blocks are:
1. Extracted from the Gemini response
2. Stripped from the visible reply
3. Saved asynchronously to the knowledge repo via `kbReader.SaveFact()`

The system prompt tells Gemini to skip opinions, questions, and already-known facts.

### Business Document Lookup

The system prompt has rules for company information queries:

- **Business registration** (`사업자등록증`): provides exact values for registration numbers, corporate registration numbers, representative names, company address, business type
- **Financial details**: bank account numbers, seals (`인감`), articles of incorporation (`정관`)
- **Original document links**: always includes links to original files (Google Drive/Notion) when available

Example:
```
User: 사업자등록번호 알려줘
Bot:  사업자등록번호 123-45-67890임. 원본: <URL|사업자등록증>
```

### Response Formatting

Gemini responses are converted from Markdown to Slack mrkdwn before posting:

| Markdown | Slack mrkdwn | Display |
|----------|-------------|---------|
| `**bold**` | `*bold*` | **bold** |
| `[text](url)` | `<url\|text>` | linked text |
| `## Header` | `*Header*` | bold text |
| `~~strike~~` | `~strike~` | ~~strike~~ |

Replies are capped at 10,000 characters overall and split into 3,000-character Slack Block Kit sections at paragraph or line boundaries, so a long answer arrives as multiple consecutive blocks rather than a single oversized message that Slack would reject.

If a `===REACT===` block was present and the model's response is empty after stripping the `===LEARN===` and `===REACT===` metadata blocks (for example, a reply that consists of only a reaction emoji directive), the handler skips the Slack post call entirely instead of sending an empty Block Kit payload that Slack drops silently. The emoji reaction is still applied to the user's message.

### Knowledge Retrieval

The bot uses a two-stage hierarchical approach to read the markdown knowledge repo:

1. **Load indexes**: always reads `indexes/*.md` (topics, keywords, people, weekly summaries) and source/channel READMEs
2. **Score sections**: splits each index into sections (by `##` headers), counts keyword matches against the query
3. **Extract references**: finds markdown links (`](path.md)`) in high-scoring sections
4. **Path matching**: also matches query keywords against all detail file paths
5. **Load details**: reads the top 15 highest-scoring detail files
6. **Build context**: combines indexes + relevant details into the Gemini prompt

---

## Connected Systems (Plugins)

Plugins connect the bot to systems such as groupware. Each person connects their own account, the model can look things up at once, and anything that changes the other system waits for that person to press a button. The DaouOffice plugin (`plugins/daouoffice`) is the first one.

### Setup

| Env var | Meaning |
|---|---|
| `PLUGIN_SECRET_KEY` | base64 of 32 random bytes (`openssl rand -base64 32`). Seals stored credentials. Without it, plugins that need accounts stay off. |
| `DAOUOFFICE_ENABLED` | `true` to start the DaouOffice plugin |
| `DAOUOFFICE_COMMAND` | Command line that starts the plugin, split like a shell would but never run through one |
| `DAOUOFFICE_DATA_DIR` | Plugin database, files and the attachment inbox |
| `DAOUOFFICE_CONFIG` | Company rules JSON (server only, never committed) |

The plugin starts in the background, so a slow or broken plugin never delays the bot. The log says why it is off (not enabled, no key, bad command, failed start) or how many tools it registered.

### Connecting an account

1. The first time someone talks to the bot after the plugin is enabled, the bot answers as usual, then sends them a DM with a **연결하기** button. It asks once per person. Connect prompts only go by DM, never in a channel.
2. The button opens a form with the plugin's fields (아이디, 비밀번호, and the "기존 접속을 끊어도 됩니다" checkbox). Slack text inputs cannot mask what is typed, so the password field is labeled "비밀번호 (앱 비밀번호 권장)" and the form says the values are stored encrypted and never appear in the chat.
3. On submit the modal closes, the bot DMs "확인 중", signs in once to check, and DMs the outcome: "연결했습니다: <name>" or the reason. A wrong password is not retried, so the account does not get locked.

Passwords are never typed into the chat, never shown to the model, and never logged. The bot keeps Socket Mode debug logging off, because in debug mode slack-go prints raw payloads; a filter withholds modal submissions even if someone turns it on.

### Approving a submission

Tools that submit something (구매 품의서, 검수조서, 지출결의, 출장, 증명서, 상신취소) only prepare a preview when the model calls them:

1. The bot replies, uploads any preview images into the thread, and posts the preview with **상신** and **취소** buttons.
2. Only the person who asked can press them. Anyone else gets a DM saying so, and nothing changes.
3. **상신** shows "상신 중…" on the prompt, submits, posts the result in the thread, and updates the prompt with the outcome. Private files (certificates) go to the person by DM, and the thread says "개인정보가 있어 DM으로 보냈습니다".
4. Pressing twice submits once.
5. A pending preview expires after 30 minutes; its prompt then reads "시간이 지나 취소했습니다. 다시 요청해 주세요."

Typing exactly `승인`, `상신`, `진행`, `ok` or `OK` in the thread approves the person's pending preview, and `취소` cancels it, without going through the model. This also works in workspaces where buttons are not available.

Which tools wait for approval is decided by the plugin's tool metadata and fails closed: a tool runs at once only when its `_meta["xylolabs/kind"]` is `read` or `local` (or, without a kind, when it is annotated read-only). Everything else waits for the button.

Disconnecting works the same way. When someone asks the bot to disconnect their account, it posts **연결 해제** and **취소** buttons and removes the stored ID and password only after the owner presses **연결 해제**, so text the model reads (a document, a forwarded message) cannot disconnect anyone.

### Another session is open

A DaouOffice account can be signed in in one place only. If the person is signed in elsewhere and did not tick the checkbox when connecting, the bot asks first: **끊고 진행** signs in (ending the other session) and runs the original message again; **취소** drops it. When this happens at submission time, the bot offers **끊고 상신** instead.

A restart or deploy waits for a submission that is already running (up to about five minutes) before it stops the plugin; the systemd unit uses `KillMode=mixed` so the plugin is not stopped underneath it. No new submission starts once the restart has begun: a press that arrives then gets "재시작 중입니다…", and a submission that was still signing in stays pending, so replying `승인` in its thread after the restart finishes it. If the bot still stops mid-submission (a crash, a kill), it marks the submission failed on the next start and DMs the person to check the document box, because the outcome is unknown.

---

## Usage Examples

### Mention in a Channel

```
User: @xylolabs-kb How do I deploy the API to production?
Bot:  The deployment process involves...
      [detailed response grounded in KB content]

      You can check it here: <URL|Original Document>
```

### Direct Message

```
User: (DM) How do we handle authentication?
Bot:  (DM reply) Authentication is configured via OAuth2...
      [response grounded in KB documents about auth]
```

### With Attachments

```
User: @xylolabs-kb Can you explain what's in this PDF?
      [uploads architecture.pdf]
Bot:  This PDF describes the system architecture...
      [Gemini vision processes the PDF]
      [Response synthesizes PDF content + KB context]
```

### When KB Doesn't Have Content

```
User: @xylolabs-kb How do I set up a Mars colony?
Bot:  몰라요. 그런 정보 없음.
```

---

## Supported File Types in Attachments

When users attach files to messages they send to the bot, the system extracts content:

| Format | Extraction Method | Size Limit |
|--------|-------------------|-----------|
| **PDF** | Pure-Go PDF parser (text layers) | 10 MB |
| **PNG/JPG/GIF/WEBP** | Gemini vision API | 10 MB |
| **DOCX** | ZIP + XML parsing | 10 MB |
| **XLSX** | ZIP + XML parsing, extracts cell values | 10 MB |
| **PPTX** | ZIP + XML parsing, extracts slide text | 10 MB |
| **Text files** (.txt, .csv, .json) | Direct read | 10 MB |
| **Web URLs** (in message text) | Article extraction (readability algorithm) | 10 MB |

---

## Configuration Details

### Response Quality

1. **Index quality**: well-organized `indexes/*.md` files with links to detail documents improve retrieval
2. **Gemini model**: `gemini-4-hydrogen` is recommended; see [Gemini models](https://aistudio.google.com/docs/models) for alternatives
3. **Thinking level**: responses use low thinking level by default for fast response times

### Rate Limiting

- **Tier**: Gemini API limits depend on your billing plan (free tier: 60 requests/minute)
- **Handling**: The Gemini client retries a 429 or 5xx response (3 attempts in all, waiting 1 second and then 2 seconds between them). If the last attempt fails, the bot replies with `An error occurred:` followed by the client's error text, such as `gemini: API error 429 ...`

### Timeout

The Gemini client has a default 120-second timeout. The bot uses `ThinkingLevel: "low"` (2048 token budget) by default for fast response times.

### File Limits

- Maximum file download size: 10 MB per attachment
- Maximum reply length: 10,000 characters (split into 3,000-character Slack Block Kit sections)

---

## Troubleshooting

### The bot replies "An error occurred: ..."

The text after the colon is the error returned by the Gemini client.

**Causes:**
- Gemini API key is invalid or expired
- API quota exceeded
- Network timeout

**Solution:**
1. Check the API key for the configured LLM endpoint
2. Check Google AI Studio for quota status
3. Check bot logs: `docker compose logs xylolabs-kb | grep bot`

### Bot doesn't respond to @mentions

**Causes:**
- Bot hasn't joined the channel (auto-join requires `channels:join` scope)
- Both `GEMINI_API_KEY` and `LLM_API_KEY` are empty
- Event Subscriptions not configured (must have `message.channels`, `message.im`, `channel_created`)

**Solution:**
1. Verify `channels:join` scope is added (the bot auto-joins all public channels)
2. Verify all required event subscriptions are enabled
3. Set `GEMINI_API_KEY` or `LLM_API_KEY` in `.env`
4. Reinstall the app after adding scopes

### Bot doesn't respond to DMs

**Causes:**
- `im:read` or `im:write` scopes missing
- DM history isn't being fetched
- DM channel is not in the bot's accessible IM list (event came from a DM the bot is not a participant in, and such events are dropped on purpose)

**Solution:**
1. Verify `im:history`, `im:read`, `im:write` scopes are present
2. Restart the bot service: `docker compose restart xylolabs-kb`
3. Confirm the user has at least one prior DM with the bot. Check the journal for `refreshed accessible IM list` to see how many DM channels the connector knows about. The next refresh happens every 10 minutes; cache misses also trigger a one-shot `conversations.info` check.

### "I don't have information about that" too often

**Causes:**
- KB doesn't have relevant documents
- Search query isn't matching documents well

**Solution:**
1. Check what's in the KB: `curl http://localhost:8080/api/v1/stats | jq '.total_documents'`
2. Test search manually: `curl "http://localhost:8080/api/v1/search?q=your+question&limit=5"`
3. If results are irrelevant, add more detailed documentation to Slack/Google/Notion
4. Use more specific question phrases

With `CONSOLE_PASSWORD` set, the routes in steps 1 and 2 answer 401 to a request without a console session unless it comes directly from a loopback address. Under Docker Compose, run curl inside the container: `docker compose exec xylolabs-kb curl -s http://localhost:8080/api/v1/stats`.

### "Gemini Vision isn't processing my image"

**Causes:**
- Image format not supported (only PNG, JPG, GIF, WEBP)
- Image is corrupted or too large (>10 MB)
- Gemini API doesn't have vision capability enabled

**Solution:**
1. Convert image to PNG or JPG
2. Compress if over 10 MB
3. Verify `GEMINI_API_KEY` has vision access (free tier usually does)

### Attachment extraction slow

**Causes:**
- Large file
- Network latency to Gemini API

**Solution:**
1. For PDFs: ensure text layer exists (not pure scanned image)
2. Use compressed image formats (WEBP is smallest)
3. Check network latency: `ping generativelanguage.googleapis.com`

---

## Best Practices

### For Users

1. **Be specific**: "How do I fix the auth bug?" yields better results than "help"
2. **Use proper terminology**: use domain-specific terms that appear in KB content
3. **Ask one question at a time**: multiple questions in one message may confuse the bot
4. **Follow source links**: the system prompt tells the bot to include the original URL (Google Drive or Notion) when the reference material has one, and not to reveal which documents it referenced. Open the link to review the answer for accuracy

### For KB Maintainers

1. **Keep docs fresh**: outdated docs confuse the bot and users
2. **Use consistent terminology**: if your team says "deployment" and "release" interchangeably, add both as index terms
3. **Structure docs clearly**: use headers and short paragraphs; bot extracts snippets and they should be self-contained
4. **Add examples**: bot can cite specific code examples if they're in the KB
5. **Link related docs**: use cross-references so bot can build broader context

---

## Advanced Configuration

### Custom Models

To use a different Gemini model, set `GEMINI_MODEL` (see the [Gemini models list](https://ai.google.dev/gemini-api/docs/models) for current IDs):

```env
GEMINI_MODEL=gemini-4-hydrogen
```

Setting `LLM_ENDPOINT` (see [README.md](../README.md#gemini-ai)) routes the bot through an OpenAI-compatible provider such as OpenRouter instead of native Gemini. Use a provider-prefixed `GEMINI_MODEL` (e.g. `google/gemini-4-hydrogen`) in that mode. Google Search grounding is disabled whenever `LLM_ENDPOINT` is set.

### Disable the Bot

To disable bot functionality while keeping KB ingestion, leave both API keys empty:

```env
# A non-empty GEMINI_API_KEY enables the LLM client.
GEMINI_API_KEY=
# Leave LLM_API_KEY empty too.
LLM_API_KEY=
```

The bot will not respond to messages, but full KB search is still available via the API.

---

## Architecture Details

The bot handler is `internal/bot/handler.go`; it calls `kbrepo.Reader.BuildContext(query)` to load relevant markdown context. File attachments are processed in `internal/extractor/`.
