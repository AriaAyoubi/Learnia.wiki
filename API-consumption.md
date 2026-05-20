# Important information for Deadline 5


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 5** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section your group must design, implement and test a client application that uses the RESTful API implemented by you. If you utilize HTML and JavaScript, it is mandatory that the HTML is contained in static files. It means that your server cannot generate HTML dynamically (using PHP,  JSP or any other block script language).  All modifications made to the webpage must be done in the client side using javascript. Of course,  you can use anchors (<a>) to load a new URL. Please, consider  the <a href="http://en.wikipedia.org/wiki/Same_origin_policy">Same Origin Policy"</a>  because it might cause problems to your client implementation. It is recommend to host the files in a local HTTP server and not directly in your file system. We will give you more instructions in Exercise 4. 

In addition, must create an auxiliary service that interacts with your API (and possibly the client). More information in Exercise 4.

</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Learn how to use APIs</li>
<li>Implement a client that uses the project API</li>
<li>Implement an auxiliary service that interacts with your API</li>
</ul>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 25 points)</strong>
</summary>

<bloquote>
You can get a maximum of 25 points after completing this section. You can check more detailed assessment criteria in the Lovelace return box for Deadline 5. 
</bloquote>

</details>

---

# RESTful Client


## Client application description
### Overview

Learnia TUI is a **terminal-based study assistant** built with [Textual](https://github.com/Textualize/textual), a modern Python ncurses-equivalent framework. It gives students a fully keyboard-driven interface to the Learnia platform without requiring a web browser.

**Goals of the application:**
- Let students upload study materials (PDF, PPTX, TXT) directly from the terminal and track processing status in real time.
- Trigger AI analysis on uploaded documents and review AI-generated **summaries**, **key concepts**, and **flashcard sets** in a tabbed viewer.
- Run an interactive **flashcard quiz** (self-assessment) using the AI-generated cards, with a score summary at the end.
- Manage personal API keys (create, list, revoke) with one-click clipboard copy of the new key.
- Export AI study materials to portable file formats (Markdown, Anki TSV, plain text) through the auxiliary export service.

**Why would a user prefer the TUI over a web client?**  
Students who work predominantly in the terminal (e.g. on a remote server via SSH) can use Learnia without switching context to a browser. The application works in any terminal that supports 256-colour ANSI codes, including VS Code's integrated terminal.

**API resources consumed by this client:**

| Service | Endpoints used | Purpose |
|---|---|---|
| Auth service | `GET /api/v1/auth/validate` | Validate the API key at login |
| Auth service | `GET /api/v1/auth/keys` | List API keys |
| Auth service | `POST /api/v1/auth/keys` | Create API key |
| Auth service | `DELETE /api/v1/auth/keys/{id}` | Revoke API key |
| Document service | `GET /api/v1/documents` | List documents |
| Document service | `POST /api/v1/documents/upload` + `POST /api/v1/documents` | Upload and register a document |
| Document service | `DELETE /api/v1/documents/{id}` | Delete a document |
| AI service | `POST /api/v1/ai/analyze` | Trigger AI analysis |
| AI service | `GET /api/v1/ai/materials/{id}` | Retrieve AI-generated materials |
| AI service | `DELETE /api/v1/ai/materials/{id}` | Delete AI materials |
| Export service | `GET /export/{id}?format=…` | Export materials to a file |

---

### Functional requirements

The diagram below maps each use case to the API resource it depends on.

```mermaid
graph LR
    Student((Student))
    Admin((Admin))

    Student --> UC1["Authenticate with API key\n→ GET /api/v1/auth/validate"]
    Student --> UC2["View dashboard & service health\n→ GET /actuator/health (each service)"]
    Student --> UC3["Upload study document\n→ POST /documents/upload\n→ POST /documents"]
    Student --> UC4["Browse document list\n→ GET /documents"]
    Student --> UC5["Delete document\n→ DELETE /documents/{id}"]
    Student --> UC6["Trigger AI analysis\n→ POST /ai/analyze"]
    Student --> UC7["View AI summary\n→ GET /ai/materials/{id}"]
    Student --> UC8["View key concepts\n→ GET /ai/materials/{id}"]
    Student --> UC9["View flashcards\n→ GET /ai/materials/{id}"]
    Student --> UC10["Take flashcard quiz\n(client-side, uses cached materials)"]
    Student --> UC11["Delete AI materials\n→ DELETE /ai/materials/{id}"]
    Student --> UC12["Export study materials\n→ GET /export/{id}?format=…"]

    Admin --> UC1
    Admin --> UC13["List API keys\n→ GET /api/v1/auth/keys"]
    Admin --> UC14["Create API key\n→ POST /api/v1/auth/keys"]
    Admin --> UC15["Revoke API key\n→ DELETE /api/v1/auth/keys/{id}"]
    Admin --> UC16["Copy API key to clipboard\n(client-side OS integration)"]

    UC6 --> UC7
    UC6 --> UC8
    UC6 --> UC9
    UC9 --> UC10
```

---


## Client design
### GUI layout

The TUI uses a header/sidebar/content/footer layout. The exact widget composition for each screen is shown below.

```mermaid
graph TD
    subgraph LoginScreen
        LS_logo[ASCII logo]
        LS_input[Input: X-API-Key]
        LS_status[Status label]
        LS_btn[Button: Connect]
        LS_footer[Footer — Ctrl+Q Quit]
    end

    subgraph DashboardScreen
        DS_sidebar["Sidebar\n[1] Documents · [2] API Keys · Quit"]
        DS_health["Health panel\n✓/✗ doc · ai · auth services"]
        DS_stats[Stats: document count]
        DS_footer[Footer — 1·2·Esc]
    end

    subgraph DocumentsScreen
        DoS_toolbar["Toolbar — Upload·Delete·Analyze·Refresh"]
        DoS_table["DataTable: Title | Type | Status | Created"]
        DoS_status[Status bar]
        DoS_footer[Footer — U·D·A·R·Enter·Esc]
    end

    subgraph UploadModal
        UM_title[Title input]
        UM_path[File path input]
        UM_btns[Upload · Cancel]
    end

    subgraph DocumentDetailScreen
        DD_infobar["Info bar: Title | Type | Status | ID"]
        DD_action["Action bar — Analyze·Quiz·Export·Delete Materials·Back"]
        DD_tabs["TabbedContent\n📝 Summary | 🔑 Key Concepts | 🃏 Flashcards"]
        DD_status[Status bar]
        DD_footer[Footer — A·Q·E·X·Esc]
    end

    subgraph QuizScreen
        QZ_progress["Progress bar: card N/total · ✓ N ✗ N"]
        QZ_question["Question box (accent border)"]
        QZ_answer["Answer box (success border, hidden until reveal)"]
        QZ_hint[Hint label]
        QZ_action["Action bar — Reveal·Got it·Try again·Back"]
        QZ_results["Results view (shown on finish)\nScore · Verdict · Retry hint"]
    end

    subgraph ExportModal
        EM_select["Format selector\nMarkdown · Anki TSV · Plain text"]
        EM_path[Save-path input]
        EM_btns[Export · Cancel]
    end

    subgraph APIKeysScreen
        AK_toolbar["Toolbar — New Key · Revoke"]
        AK_table["DataTable: Note | Active | Created | ID"]
        AK_status[Status bar]
        AK_footer[Footer — N·R·Esc]
    end

    subgraph NewKeyModal
        NKM_userid[User ID input]
        NKM_note[Note input]
        NKM_btns[Create · Cancel]
    end

    subgraph KeyCreatedModal
        KCM_value[Key value label]
        KCM_copy[Copy to Clipboard button]
        KCM_done[I've copied it button]
    end
```

---

### Screen workflow

Solid arrows = screen navigation. Dashed arrows = in-place actions that stay on the same screen. Stadium shapes = modal dialogs.

```mermaid
flowchart TD
    Start(["▶  App Launch"])
    Quit(["■  Quit"])

    %% ── Main screens ──────────────────────────────────────────────
    Login["LoginScreen\nEnter X-API-Key · Connect"]
    Dashboard["DashboardScreen\nHealth status · Doc count · Navigation"]

    subgraph DocFlow ["Document flow"]
        Documents["DocumentsScreen\nDocument list table"]
        Detail["DocumentDetailScreen\nSummary · Key Concepts · Flashcards"]
        Quiz["QuizScreen\nFlashcard self-assessment"]
    end

    subgraph KeyFlow ["API key flow"]
        APIKeys["APIKeysScreen\nAPI keys table"]
    end

    %% ── Modal dialogs ─────────────────────────────────────────────
    UploadModal(["UploadModal\nTitle + File path"])
    DeleteDocModal(["DeleteModal\nConfirm document deletion"])
    ExportModal(["ExportModal\nFormat + Save path"])
    NewKeyModal(["NewKeyModal\nUser ID + Note"])
    KeyCreatedModal(["KeyCreatedModal\nKey value · Copy to clipboard"])
    RevokeModal(["RevokeModal\nConfirm key revocation"])

    %% ── Transitions ───────────────────────────────────────────────
    Start --> Login

    Login -->|"✓  valid key"| Dashboard
    Login -->|"✗  invalid / error"| Login

    Dashboard -->|"press  1"| Documents
    Dashboard -->|"press  2"| APIKeys
    Dashboard -->|"Ctrl+Q"| Quit

    %% Document flow
    Documents -->|"Esc"| Dashboard
    Documents -->|"U  — upload"| UploadModal
    Documents -->|"Enter — open row"| Detail
    Documents -->|"D  — delete"| DeleteDocModal
    Documents -.->|"A  analyze · R  refresh"| Documents

    UploadModal   -->|"Submit / Cancel"| Documents
    DeleteDocModal -->|"Confirm / Cancel"| Documents

    Detail -->|"Esc"| Documents
    Detail -->|"Q  — quiz  (flashcards loaded)"| Quiz
    Detail -->|"E  — export  (materials loaded)"| ExportModal
    Detail -.->|"A  analyze · X  delete materials"| Detail

    ExportModal -->|"Export / Cancel"| Detail

    Quiz -->|"Esc"| Detail
    Quiz -.->|"Space reveal · Y · N · R retry"| Quiz

    %% API key flow
    APIKeys -->|"Esc"| Dashboard
    APIKeys -->|"N  — new key"| NewKeyModal
    APIKeys -->|"R  — revoke"| RevokeModal

    NewKeyModal    -->|"Created"| KeyCreatedModal
    NewKeyModal    -->|"Cancel"| APIKeys
    KeyCreatedModal -->|"Dismiss"| APIKeys
    RevokeModal    -->|"Confirm / Cancel"| APIKeys
```

## Client implementation

The TUI client is implemented in Python using the **Textual** framework (v0.47.1). All HTTP communication is handled by **httpx** (v0.25.1) via a thin wrapper class `LearniaClient` in `api/client.py`. The application authenticates all requests using the `X-API-Key` header.

**Source code:** https://github.com/AriaAyoubi/Learnia/tree/main/client-tui

**Full installation and run instructions** are in the [client-tui README](https://github.com/AriaAyoubi/Learnia/blob/main/client-tui/README.md).

Key implementation decisions:
- Textual's `work()` decorator wraps every API call so network I/O runs in a thread pool and never blocks the UI event loop.
- The `LearniaClient` is created once on the `App` object after login and shared across all screens via `self.app.api_client`.
- Service base URLs default to the live Rahti deployment but can be overridden via environment variables (`LEARNIA_DOC_URL`, `LEARNIA_AI_URL`, `LEARNIA_AUTH_URL`) for local development.
- All destructive actions (delete document, revoke key) are guarded by a confirmation modal before the API call is made.
- The login screen validates the API key against `GET /api/v1/auth/validate` rather than a health endpoint, ensuring that an incorrect key is rejected before navigation.

```
client-tui/
├── app.py                    # Entry point — LearniaApp(App)
├── pyproject.toml            # Ruff linter configuration
├── requirements.txt          # Python dependencies
├── api/
│   ├── __init__.py
│   └── client.py             # LearniaClient — all HTTP calls (httpx)
└── screens/
    ├── __init__.py
    ├── login.py              # LoginScreen
    ├── dashboard.py          # DashboardScreen
    ├── documents.py          # DocumentsScreen + UploadModal + DeleteModal
    ├── document_detail.py    # DocumentDetailScreen + ExportModal
    ├── quiz.py               # QuizScreen (flashcard self-assessment)
    └── api_keys.py           # APIKeysScreen + NewKeyModal + RevokeModal + KeyCreatedModal
```

---


# Auxiliary Service

## Service description
### Overview

The **export-service** is a Python/FastAPI microservice that converts AI-generated study materials stored in the ai-service into portable, user-ready file formats.

**Goals:**
- Provide a single, format-agnostic export endpoint so the TUI client can download study materials without embedding any formatting logic.
- Support three output formats: Markdown study guide (`.md`), Anki-importable TSV deck (`.txt`), and plain-text printable notes (`.txt`).
- Act as a dedicated format-translation layer so the ai-service remains format-agnostic and each service has a clear, single responsibility.

**How it interacts with the API:**
1. The TUI client calls `GET /export/{document_id}?format=<fmt>` with an `X-API-Key` header.
2. The export-service forwards the key to the auth-service (`POST /api/v1/auth/keys/validate`) to authenticate the caller.
3. On success, it fetches the JSON materials from the ai-service (`GET /api/v1/ai/materials/{id}`).
4. It runs the appropriate formatter and streams back the resulting file bytes with a `Content-Disposition: attachment` header.

**Source code:** https://github.com/AriaAyoubi/Learnia/tree/main/python-services/export-service

---

### Functional requirements

The diagram below shows how the export-service communicates with the other services in the ecosystem.

```mermaid
graph LR
    subgraph Client
        TUI["TUI Client\n(client-tui)"]
    end

    subgraph Python Services
        ES["export-service\n:8004"]
        AI["ai-service\n:8003"]
        AUTH["auth-service\n:8085"]
    end

    TUI -->|"GET /export/{id}?format=…\nX-API-Key"| ES
    ES -->|"GET /api/v1/ai/materials/{id}\nX-API-Key"| AI
    ES -->|"POST /api/v1/auth/keys/validate\nX-API-Key"| AUTH
```

**Export formats supported:**

| `format` value | MIME type | Extension | Content |
|---|---|---|---|
| `markdown` | `text/markdown` | `.md` | H1/H2 study guide with bold Q/A flashcards |
| `anki` | `text/plain` | `.txt` | Anki-importable TSV with `#separator:tab` headers |
| `text` | `text/plain` | `.txt` | Plain-text study sheet with ASCII section headers |

**API surface of the export-service:**

| Method | Path | Description |
|---|---|---|
| GET | `/health` | Liveness probe — returns `{"status":"healthy"}` |
| GET | `/` | Service info and list of supported formats |
| GET | `/export/{document_id}?format=…` | Download study materials in the requested format |

---
## Auxiliary service implementation

The export-service is fully implemented. See [python-services/export-service/](https://github.com/AriaAyoubi/Learnia/tree/main/python-services/export-service) for source code, tests, and Dockerfile.

All 29 tests pass (18 formatter unit tests + 11 router integration tests). Run with:

```bash
cd python-services/export-service
source .venv/bin/activate
pytest tests/ -v
```

---


# Use of AI

**Claude Code (Anthropic)** was used throughout this deliverable as a coding assistant. Specifically:
- Generating boilerplate for Textual screens (widget composition, keybindings, CSS layout) based on specification prompts.
- Debugging async/threading issues in the TUI (`work()` decorator usage, thread-safe `notify()` calls).
- Generating the export-service formatter functions (`to_markdown`, `to_anki_csv`, `to_plain_text`) from format specifications.
- Writing the pytest test suite for the export-service formatters and router.


All generated code was reviewed, tested, and adjusted by the team before committing. Claude was not given access to any external systems or credentials.

---

# Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
| TUI client design and implementation (all screens, API client, quiz) | Seyedehsahar Fatemi Abhari | 17h |
| Export service design, implementation, and tests | Seyedehsahar Fatemi Abhari | 10h |
| Wiki documentation for Deadline 5 | Seyedehsahar Fatemi Abhari | 4h |
| TUI testing and code review | Amirhossein Ayoubi Khosroshahi | 15h |
| Export service deployment on Rahti and integration testing | Amirhossein Ayoubi Khosroshahi | 12h |
| Export service README and auxiliary service documentation | Amirhossein Ayoubi Khosroshahi | 4h |
