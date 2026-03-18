# Important information for Deadline 3


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 3** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section you must implement a RESTful API. <strong>The minimum requirements are summarized in the&nbsp;<a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. If you do not meet the minimum requirements this section WILL NOT be evaluated. Please, remember that the API should be use a Resource Oriented Architecture</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Implement a RESTful API</li>
<li>Write tests for the API</li>
</ul>
</bloquote>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 21 points)</strong>
</summary>

<bloquote>
You can get a maximum of 21 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API implementation

## List of implemented resources

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
A list of all resourcess. Each resource should include its URL, a short description and supported methods. You should mark also which is the name of the class implementing the resource (if you have implemented such resource) Consider that you do not need to implement every resource you initially planned. &nbsp; The minimum requirements are summarized in the <a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum requirements section</a> from the Project work assignment. 

</bloquote>

</details>

---

The Learnia API is accessible through a central API Gateway at `http://localhost:8080`. All public requests pass through the gateway, which routes to the appropriate microservice.

### Authentication Service (`/api/v1/auth`) — implemented by `AuthController`

| Resource name | Resource URL | Resource description | Supported Methods | Implemented |
|:---:|:---:|:---:|:---:|:---:|
| User Registration | `/api/v1/auth/register` | Register a new user account | POST | ✓ |
| User Login | `/api/v1/auth/login` | Authenticate and obtain JWT + refresh tokens | POST | ✓ |
| Current User Profile | `/api/v1/auth/me` | Return the authenticated user's profile | GET | ✓ |
| Token Refresh | `/api/v1/auth/refresh` | Exchange refresh token for new access token | POST | ✓ |
| Logout | `/api/v1/auth/logout` | Revoke tokens and invalidate session | POST | ✓ |

### User Service (`/api/v1/users`) — implemented by `UserController`

| Resource name | Resource URL | Resource description | Supported Methods | Implemented |
|:---:|:---:|:---:|:---:|:---:|
| User Collection | `/api/v1/users` | Create a new user (internal, called by auth-service) | POST | ✓ |
| User by ID | `/api/v1/users/{id}` | Retrieve user by UUID | GET | ✓ |
| User by Email | `/api/v1/users/email/{email}` | Retrieve user by email address | GET | ✓ |
| User by Username | `/api/v1/users/username/{username}` | Retrieve user by username | GET | ✓ |
| User Profile | `/api/v1/users/{id}/profile` | Update user profile fields | PUT | ✓ |
| User Deactivation | `/api/v1/users/{id}/deactivate` | Soft-delete / deactivate a user | PUT | ✓ |
| User Verification | `/api/v1/users/{id}/verify` | Mark user email as verified | PUT | ✓ |
| Password Verification | `/api/v1/users/verify-password` | Verify raw password against hash (internal) | POST | ✓ |

### Document Service (`/api/v1/documents`) — implemented by `DocumentController`

| Resource name | Resource URL | Resource description | Supported Methods | Implemented |
|:---:|:---:|:---:|:---:|:---:|
| Document Collection | `/api/v1/documents` | List all documents / Create a document record | GET, POST | ✓ |
| Document by ID | `/api/v1/documents/{id}` | Retrieve a single document by UUID | GET | ✓ |
| Document Upload | `/api/v1/documents/upload` | Upload a file (multipart/form-data) | POST | ✓ |

### Processing Service (`/api/v1/processing`) — implemented by `routers/processing.py`

| Resource name | Resource URL | Resource description | Supported Methods | Implemented |
|:---:|:---:|:---:|:---:|:---:|
| Processing Health | `/api/v1/processing/health` | Health check for processing service | GET | ✓ |
| Document Process | `/api/v1/processing/process` | Upload a PDF, PPTX, or TXT file and receive extracted text as chunks | POST | ✓ |

### Other Python Microservices (health endpoints only at this stage)

| Resource name | Resource URL | Resource description | Supported Methods | Implemented |
|:---:|:---:|:---:|:---:|:---:|
| Content Health | `/api/v1/content/health` | Health check for content service | GET | ✓ |
| AI Health | `/api/v1/ai/health` | Health check for AI service | GET | ✓ |
| Question Health | `/api/v1/questions/health` | Health check for question service | GET | ✓ |
| Quiz Health | `/api/v1/quizzes/health` | Health check for quiz service | GET | ✓ |

---

## Basic implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the RESTful API&nbsp;</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to setup and run your server </li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup the framework.</li>
			<li>How to populate and setup the database.</li>
			<li>How to setup (e.g. modifying any configuration files) and run your RESTful API.</li>
			<li>The URL to access your API (usually <em>nameofapplication/api/version/</em>)=&gt; the path to your application. We mean the entry point, the main endpoint of your API.</li>
		</ul>
	</li>
</ol>
<em>Do not forget to include in the <a href="doc/README.md">README.md</a> file which is the path to access to your application remotely.</em>

<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). 
&nbsp;<strong>In addition should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or generated with the help of AI. Always provide a link to the original source. This includes links to the course material.</strong>
</bloquote>

</details>

---
:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

### RESTful API testing
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The code to test your RESTful API (Functional test)
		<ul>
			<li>The code of the test MUST be commented indicating what you are going to test in each test case.</li>
			<li>The test must include values that force error messages</li>
		</ul>
	</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to execute your tests.</li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>Instructions on how to run the different tests for your application.</li>
		</ul>
	</li>
</ol>
Do not forget to include in the <a href="doc/README.md">README.md</a> the instructions on how to run your tests. Discuss briefly which were the main errors that you detected thanks to the functional testing.

Remember that you MUST implement a functional testing suite. A detailed description of the input / output in the a REST client plugin.

In this section it is your responsibility that your API handles requests correctly. All of the supported methods for each resource should work. You also need to show that invalid requests are properly handled, and that the response codes are correct in each situation.
</bloquote>

</details>

---
Functional tests are located in `tests/` and cover the Auth Service and Document Service. Run with:

```bash
pip install -r tests/requirements.txt
pytest tests/ -v
```

**Main errors discovered and fixed through testing:**

- `DocumentController` was mapped to `/documents` instead of `/api/v1/documents`, making all document endpoints unreachable through the API Gateway. This was caught immediately when the list test returned 404.
- `POST /api/v1/documents` was returning `200 OK` instead of `201 Created`. The uniform interface test failed, prompting the fix to return `ResponseEntity.status(HttpStatus.CREATED)`.
- Logout blacklisting was verified end-to-end: after calling `POST /logout`, the same access token is correctly rejected on `GET /me` with 401.

---

## REST conformance

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain briefly how your API meets REST principles. Focus specially in presenting the 4 principles: <strong>Addressability, Uniform interface, Statelessness and Connectedness</strong>. Provide examples (e.g. how does each HTTP method work in your API). 
</bloquote>

</details>

---

### 1. Addressability

Addressability means that every resource in the API has a unique, stable URI that can be used to access it directly. Clients can bookmark, share, or cache any resource using its URI alone.

The Learnia API follows a consistent URI hierarchy:

```
/api/v1/{service}/{resource}/{id}/{sub-resource}
```

- `/api/v1/` — version prefix, shared across all services
- `{service}` — logical service name (auth, users, documents, …)
- `{resource}` — plural noun for the resource collection
- `{id}` — UUID uniquely identifying a single resource instance
- `/{sub-resource}` — optional nested action (e.g., `/profile`, `/deactivate`)

**Example 1 — Retrieving a specific user**

Every user has a globally unique UUID. This URI is stable and will always identify the same person:

```
GET /api/v1/users/3fa85f64-5717-4562-b3fc-2c963f66afa6
```

Response:
```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "email": "alice@example.com",
  "username": "alice",
  "firstName": "Alice",
  "lastName": "Smith",
  "role": "STUDENT",
  "isVerified": true,
  "isActive": true,
  "createdAt": "2025-09-01T10:00:00"
}
```

**Example 2 — Retrieving a specific document**

```
GET /api/v1/documents/a1b2c3d4-0000-1111-2222-333344445555
```

Response:
```json
{
  "id": "a1b2c3d4-0000-1111-2222-333344445555",
  "title": "Lecture 3: Neural Networks",
  "fileName": "lecture3.pdf",
  "fileType": "PDF",
  "fileSize": 2048000,
  "processingStatus": "COMPLETED"
}
```

**Example 3 — Alternative keys for the same resource**

The API also supports lookup by stable attributes other than UUID, providing multiple addressable paths to the same resource:

```
GET /api/v1/users/email/alice@example.com
GET /api/v1/users/username/alice
GET /api/v1/users/3fa85f64-5717-4562-b3fc-2c963f66afa6
```

All three URIs address the same user and return identical representations.

**Example 4 — Sub-resource addressing**

Actions on a specific resource are addressed as sub-resources, keeping the hierarchy consistent:

```
PUT /api/v1/users/3fa85f64-.../profile
PUT /api/v1/users/3fa85f64-.../deactivate
PUT /api/v1/users/3fa85f64-.../verify
```

URI hierarchy summary:

| Level | Pattern | Example |
|-------|---------|---------|
| Collection | `/api/v1/{resource}` | `/api/v1/documents` |
| Single item | `/api/v1/{resource}/{id}` | `/api/v1/documents/{id}` |
| Sub-resource | `/api/v1/{resource}/{id}/{sub}` | `/api/v1/users/{id}/profile` |

---

### 2. Uniform Interface

The uniform interface constraint means that the API uses HTTP methods in their standard, well-defined way, and all resources are manipulated through the same consistent interface.

#### GET — Safe, Idempotent Retrieval

GET is used exclusively for reading resources with no side effects.

```
GET /api/v1/documents
```
Response `200 OK`:
```json
[
  {
    "id": "a1b2c3d4-...",
    "title": "Lecture 3: Neural Networks",
    "fileName": "lecture3.pdf",
    "fileType": "PDF",
    "fileSize": 2048000,
    "processingStatus": "COMPLETED"
  }
]
```

```
GET /api/v1/auth/me
Authorization: Bearer <access_token>
```
Response `200 OK` — returns the authenticated user's profile without altering any server state.

#### POST — Create or Non-Idempotent Actions

POST is used for creating new resources or triggering non-idempotent operations.

```
POST /api/v1/auth/register
Content-Type: application/json

{
  "email": "bob@example.com",
  "username": "bob",
  "password": "securePassword123",
  "firstName": "Bob",
  "lastName": "Jones"
}
```
Response `201 Created`:
```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiJ9...",
  "refreshToken": "d4e5f6a7-...",
  "user": { "id": "c3d4e5f6-...", "email": "bob@example.com", ... }
}
```

Each POST to `/login` generates a new pair of tokens — correctly non-idempotent.

#### PUT — Idempotent Updates

PUT is used for updating existing resources. Calling PUT multiple times with the same body produces the same result.

```
PUT /api/v1/users/3fa85f64-.../profile
Content-Type: application/json

{
  "firstName": "Alice",
  "lastName": "Johnson",
  "avatarUrl": "https://cdn.example.com/avatars/alice.png"
}
```
Response `200 OK` — sending the same request twice leaves the user in the same state (idempotent).

```
PUT /api/v1/users/3fa85f64-.../deactivate
```
Response `204 No Content` — idempotent: calling it once or ten times leaves the user deactivated.

#### HTTP Status Codes

| Status Code | When Used |
|-------------|-----------|
| `200 OK` | Successful GET, POST (login, refresh), PUT (profile update) |
| `201 Created` | POST /register, POST /users |
| `204 No Content` | PUT /deactivate, PUT /verify, POST /logout |
| `400 Bad Request` | Missing required fields, invalid format |
| `401 Unauthorized` | Wrong credentials, missing/invalid JWT |
| `404 Not Found` | User/document not found by ID |
| `409 Conflict` | Email or username already taken |
| `500 Internal Server Error` | Unhandled exceptions |

All endpoints consume and produce `application/json`, except `/api/v1/documents/upload` which consumes `multipart/form-data`.

---

### 3. Statelessness

Statelessness requires the server to store no client session state between requests. Every request must be fully self-contained.

Learnia uses **JWT (JSON Web Token)** bearer authentication. There is no server-side session. Each HTTP request carries all required identity information in the `Authorization` header:

```
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
```

The JWT payload contains:
```json
{
  "sub": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "email": "alice@example.com",
  "role": "STUDENT",
  "iat": 1741300000,
  "exp": 1741300900
}
```

The server validates this token cryptographically on every request — it does **not** look up a session in memory or a database. Spring Security is configured as `STATELESS`:

```java
// SecurityConfig.java (Auth Service)
http.sessionManagement(sm ->
    sm.sessionCreationPolicy(SessionCreationPolicy.STATELESS)
);
```

| Token Type | Storage | TTL | Purpose |
|------------|---------|-----|---------|
| Access Token (JWT) | Client-side only | 15 min | Authenticates API calls — stateless |
| Refresh Token (UUID) | Database (`refresh_tokens`) | 7 days | Renews access tokens — durable credential, not session state |

**Stateless request flow:**

```
Request 1 — POST /api/v1/auth/login  { email, password }
  → Server issues JWT + refresh token, stores nothing about the client

Request 2 — GET /api/v1/auth/me
  Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
  → Server decodes JWT, extracts userId — no session lookup

Request 3 — GET /api/v1/documents
  Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
  → Completely independent of Requests 1 and 2
```

At logout, the access token is added to a `blacklisted_tokens` table — a revocation list, not session state. Normal stateless request handling is preserved.

---

### 4. Connectedness

Connectedness (HATEOAS) means API responses include links to related resources, allowing clients to navigate without hard-coding URIs.

Learnia implements connectedness through **`_links` hypermedia objects** and **cross-resource UUID references**.

**Document response with navigation links:**
```json
GET /api/v1/documents/a1b2c3d4-0000-1111-2222-333344445555

{
  "id": "a1b2c3d4-0000-1111-2222-333344445555",
  "title": "Lecture 3: Neural Networks",
  "processingStatus": "COMPLETED",
  "_links": {
    "self":       { "href": "/api/v1/documents/a1b2c3d4-0000-1111-2222-333344445555" },
    "collection": { "href": "/api/v1/documents" },
    "uploader":   { "href": "/api/v1/users/3fa85f64-5717-4562-b3fc-2c963f66afa6" }
  }
}
```

**Auth login response with navigation links:**
```json
POST /api/v1/auth/login → 200 OK

{
  "accessToken": "eyJhbGciOiJIUzI1NiJ9...",
  "refreshToken": "d4e5f6a7-...",
  "user": { "id": "3fa85f64-...", "email": "alice@example.com", ... },
  "_links": {
    "profile": { "href": "/api/v1/users/3fa85f64-5717-4562-b3fc-2c963f66afa6" },
    "me":      { "href": "/api/v1/auth/me" },
    "refresh": { "href": "/api/v1/auth/refresh" },
    "logout":  { "href": "/api/v1/auth/logout" }
  }
}
```

**Document list — each item with a self-link:**
```json
GET /api/v1/documents → 200 OK

[
  {
    "id": "a1b2c3d4-...",
    "title": "Lecture 3: Neural Networks",
    "_links": { "self": { "href": "/api/v1/documents/a1b2c3d4-..." } }
  }
]
```

**Cross-service connectivity via shared UUIDs:**

| From | Field | Links To |
|------|-------|----------|
| `auth/login` response | `user.id` | `GET /api/v1/users/{id}` |
| `document` | `uploadedBy` (UUID) | `GET /api/v1/users/{id}` |
| `quiz` | `document_id` (UUID) | `GET /api/v1/documents/{id}` |
| `question` | `document_id` (UUID) | `GET /api/v1/documents/{id}` |
| `content_chunk` | `document_id` (UUID) | `GET /api/v1/documents/{id}` |

---

## Extras

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Details on extra features</strong>
</summary>
<bloquote>
This section lists the additional features that will be graded as part of the API but are not required. In addition to implementing the feature you are also asked to write a short description for each. Please, note that you need to **document here** those aspects if you want to be graded. Is not enough to include them in the code. 
</bloquote>

</details>

### URL Converters

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used URL converters</strong>
</summary>
<bloquote>
Write a short rationale of how URL converters are used, including your thoughts on the possible trade-offs. Go through all URL parameters in your API and describe whether they use a converter, what property is used for converting, or why it's not using a converter.
</bloquote>
</details>

---

The Spring Boot services use Spring's built-in `UUID` path variable converter for all `{id}` parameters. When a request arrives at `/api/v1/documents/{id}` or `/api/v1/users/{id}`, Spring automatically converts the string segment to a `java.util.UUID` object before passing it to the controller method.

```java
@GetMapping("/{id}")
public ResponseEntity<DocumentResponse> getDocumentById(@PathVariable UUID id) { ... }
```

**Trade-offs:**
- If the client sends a malformed UUID (e.g. `/api/v1/documents/not-a-uuid`), Spring rejects the request with `400 Bad Request` before it reaches the service layer — free input validation with no extra code.
- The downside is that numeric or slug-based IDs are not supported, but since the entire system uses UUIDs for primary keys this is not a concern.

The Processing Service (Python/FastAPI) does not use path-based ID parameters — its `POST /process` endpoint accepts files via multipart form data, so no URL converters are needed.

---

### Schema Validation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used JSON schema validation</strong>
</summary>
<bloquote>
Write a short description of your JSON schemas, including key decision making for choosing how to validate each field.
</bloquote>
</details>

---

**Spring Boot services** use Java DTO classes as implicit schemas. Spring's `@RequestBody` deserializes incoming JSON into typed DTOs and returns `400 Bad Request` automatically if required fields are missing or the wrong type.

Key decisions:
- `email`, `password`, `username` in `RegisterRequest` — validated as non-blank strings in the controller before delegating to the service. Empty strings return `400`.
- `id` path variables are typed as `UUID` — Spring rejects malformed UUIDs with `400` at the conversion stage, before the controller is reached.
- `fileSize` in `CreateDocumentRequest` is typed `Long` — non-numeric values are rejected automatically by Jackson deserialization.

**Processing Service (Python/FastAPI)** uses Pydantic for response schema validation:

```python
class TextChunk(BaseModel):
    index: int       # zero-based position of the chunk
    text: str        # extracted text content
    char_count: int  # number of characters in this chunk

class ProcessingResponse(BaseModel):
    filename: str
    file_type: str   # one of PDF, PPTX, TXT — enforced by detect_file_type()
    chunk_count: int
    chunks: List[TextChunk]
```

FastAPI validates the uploaded file automatically via `UploadFile` — if no file is attached the request returns `422 Unprocessable Entity`. Unsupported file extensions (e.g. `.docx`) are caught by `detect_file_type()` and returned as `400 Bad Request` with a descriptive message before any processing begins.

---

### Caching

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented server side caching</strong>
</summary>
<bloquote>
Explain your caching decisions here. Include an explanation for every GET method in your API, explaining what is cached (or why it is not cached), and how long is it cached (and why). If you are using manual cache clearing, also explain when it happens.
</bloquote>
</details>

---

Redis is deployed as part of the infrastructure but is currently used exclusively for **token blacklisting** at logout — not for response caching. Below is the rationale for each GET endpoint:

| Endpoint | Cached | Reason |
|----------|--------|--------|
| `GET /api/v1/auth/me` | No | Returns the caller's live profile — must always reflect the latest state (e.g. after a profile update). Caching could return stale data. |
| `GET /api/v1/users/{id}` | No | Internal endpoint called by auth-service via Feign. Caching would complicate invalidation on profile updates. |
| `GET /api/v1/users/email/{email}` | No | Same reasoning — called during login, must return current state. |
| `GET /api/v1/documents` | No | Document list changes frequently as users upload. Stale list responses would confuse the frontend. |
| `GET /api/v1/documents/{id}` | No | Processing status field changes after upload (PENDING → COMPLETED). Caching would serve outdated status. |
| `GET /api/v1/processing/health` | No | Health checks must reflect real-time service state. |

The **JWT access token** (15-minute TTL) acts as an implicit client-side cache for identity — the server does not need to query the user database on every request, only to verify the cryptographic signature. This is the primary performance optimisation in the system.

---

### Authentication

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented authentication</strong>
</summary>
<bloquote>
Explain your authentication scheme here. Describe the authentication requirements for each resource in your API, and your reasoning for the decisions. In addition, provide a plan for how API keys will be distributed, even if the distribution is not currently implemented.
</bloquote>
</details>

---

Learnia uses **JWT Bearer Token** authentication. After a successful login or registration, the client receives a short-lived access token (15 minutes) and a long-lived refresh token (7 days). Every protected request must include the access token in the `Authorization` header:

```
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
```

The token is validated by `JwtAuthFilter` in the auth-service on every request. Spring Security is configured as `STATELESS` — no server-side session is created.

**Authentication requirements per resource:**

| Resource | Auth Required | Reason |
|----------|--------------|--------|
| `POST /api/v1/auth/register` | No | Public — anyone can create an account |
| `POST /api/v1/auth/login` | No | Public — credentials are the authentication mechanism |
| `GET /api/v1/auth/me` | Yes | Returns private profile data |
| `POST /api/v1/auth/refresh` | No | Refresh token in body serves as credential |
| `POST /api/v1/auth/logout` | Yes | Must identify the caller to blacklist their token |
| `GET /api/v1/documents` | Yes | Documents are private to the authenticated user |
| `POST /api/v1/documents` | Yes | Creating resources requires identity |
| `POST /api/v1/documents/upload` | Yes | File uploads require identity |
| `POST /api/v1/processing/process` | No | Processing service operates on uploaded bytes directly — stateless pipeline |

**API key distribution plan:**

Currently tokens are issued directly via `POST /login`. For external API consumers (e.g. third-party apps integrating with Learnia), a dedicated API key endpoint would be added to the auth-service: `POST /api/v1/auth/api-keys`. Keys would be long-lived opaque tokens stored hashed in the database, scoped to specific permissions (read-only, upload, etc.), and revokable by the user at any time.

---

# Use of AI

---

**Claude Code (Anthropic)** was used during this deliverable as a development assistant. Specifically:

- **Wiki documentation** — the REST conformance section (Addressability, Uniform Interface, Statelessness, Connectedness) was drafted with AI assistance and then reviewed and verified against the actual implementation.
- **HATEOAS implementation** — Claude Code suggested the `_links` structure and helped write the `buildAuthResponse()` and `buildDetailLinks()` helper methods in the Spring Boot controllers.
- **Processing Service** — the text extraction logic (`pdf_processor.py`, `pptx_processor.py`, `txt_processor.py`) and the chunking algorithm in `processing_service.py` were implemented with AI assistance. All code was tested against real files and verified to produce correct output.
- **Functional tests** — the test structure in `tests/test_auth.py` and `tests/test_documents.py` was generated with AI assistance and reviewed to ensure coverage of both happy paths and error cases.
- **Docker configuration** — the `docker-compose.yml` split and the Maven cache mount fixes in the Dockerfiles were done with AI assistance.

All AI-generated code was reviewed, tested, and understood before being committed.

---

# Resources allocation

|**Task** | **Student** | **Estimated time** |
|:-------:|:-----------:|:------------------:|
| Auth service implementation (register, login, me, refresh, logout, JWT) | Amirhossein Ayoubi | 8h |
| User service implementation (CRUD, verify, deactivate) | Amirhossein Ayoubi | 5h |
| Document service implementation (controller, service, DTOs, DB model) | Sahar Fatemi | 6h |
| Processing service implementation (PDF/PPTX/TXT extraction, chunking) | Ata Jodeiri | 5h |
| HATEOAS _links in Auth and Document responses | Ata Jodeiri | 2h |
| Docker setup (infra compose, services compose, Dockerfiles) | Ata Jodeiri | 3h |
| Functional tests (auth + document, 26 tests) | Ata Jodeiri | 3h |
| Wiki documentation (resource table, REST conformance, extras) | Ata Jodeiri | 3h | 


