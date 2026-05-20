# Important information for Deadline 4


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 4** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this chapter, the students&nbsp;<strong>are going to make the API available for others to use. To that end, they are going to write documentation and deploy the API in a network infrastucture to make it available for others to sue</strong>

<h3>SECTION GOALS: </h3>
<ul>
<li>Write API documentation</li>
<li>Deploy an API in an infrastucture (either Docker or server)</li>
</ul>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 19 points)</strong>
</summary>

<bloquote>
You can get a maximum of 19 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API documentation

## API Documentation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<p>Use any of the tools presented in Exercise 3 to document the API. 

For all resources you must cover:
<ul>
<li>The possible HTTP methods exposed by this resource</li>
<li>The headers in the request and responses</li>
<li>The media type utilized (in the response Content-Type header). If you are utilizing your own media-type you must describe it in the section Own media type implementation.</li>
<li>The format of the HTTP request body (just for PUT/POST), providing a clear example. If necessary, comment the example.</li>
<li>The format of the HTTP response body, providing a clear example. If necessary, comment the example.</li>
<li>The error conditions, status code and format of the error response, providing a clear example.</li>
<li><em>If you are using an hypermedia type you must provide the profile utilized, including:</em> 
<ul>
<li>Link relations. Include methods and format of the requests if they are defined in the media type. Use as much as possible IANA defined relations.</li>
<li>Semantic descriptors. If you utilize a descriptor used in some other profile (e.g. <a href="http://schema.org/docs/schemas.html">schema.org</a>) provide the link. </li>
<li>If you are extending other profiles, do not forget to link to the extended profile.</li></ul></li>
</ul>

</bloquote>

</details>

---

**Interactive API documentation (FastAPI services, live):**
- AI Service Swagger UI: `https://ai-service-learnia.2.rahtiapp.fi/docs`
- Processing Service Swagger UI: `https://processing-service-learnia.2.rahtiapp.fi/docs`
- Export Service: `https://export-service-learnia.2.rahtiapp.fi/docs`

**Base URL (production):** `https://gateway-learnia.2.rahtiapp.fi`  
**Media type:** `application/json` for all request/response bodies unless noted otherwise  
**Authentication:** `X-API-Key` header required on all protected endpoints

---

## Auth Service — API Keys (`/api/v1/auth/keys`)

---

### POST /api/v1/auth/keys — Create a new API key

**Request headers**

| Header | Required | Value |
|---|---|---|
| Content-Type | Yes | `application/json` |

**Request body**

| Field | Type | Required | Description |
|---|---|---|---|
| userId | string | Yes | UUID of the user who owns this key |
| note | string | No | Human-readable label for the key |

```json
{
  "userId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "note": "TUI client - laptop"
}
```

**Response headers**

| Header | Value |
|---|---|
| Content-Type | `application/json` |

**Response body (201 Created)**

| Field | Type | Description |
|---|---|---|
| id | UUID | Key identifier |
| keyValue | string | The plaintext key — shown only once |
| userId | UUID | Owner |
| note | string | Label provided at creation |
| active | boolean | Always `true` on creation |
| createdAt | string | ISO-8601 datetime |

```json
{
  "id": "a7c12d45-0001-0002-0003-000400050006",
  "keyValue": "dev-api-key-1-a7c12d450001000200030004",
  "userId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "note": "TUI client - laptop",
  "active": true,
  "createdAt": "2026-05-19T10:30:00"
}
```

**Status codes**

| Code | Meaning |
|---|---|
| 201 Created | Key created successfully |
| 400 Bad Request | Missing `userId` field |
| 500 Internal Server Error | Unexpected server error |

**Error example (400):**
```json
{ "error": "userId is required" }
```

---

### GET /api/v1/auth/keys — List API keys for a user

**Request headers**

| Header | Required | Value |
|---|---|---|
| X-API-Key | Yes | A valid API key |

**Query parameters**

| Parameter | Required | Description |
|---|---|---|
| userId | Yes | UUID of the user whose keys to list |

**Example request**

```http
GET /api/v1/auth/keys?userId=3fa85f64-5717-4562-b3fc-2c963f66afa6 HTTP/1.1
Host: gateway-learnia.2.rahtiapp.fi
X-API-Key: dev-api-key-1-abc123
```

**Response body (200 OK)** — JSON array of key objects (same shape as above but without `keyValue`).

```json
[
  {
    "id": "a7c12d45-0001-0002-0003-000400050006",
    "userId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "note": "TUI client - laptop",
    "active": true,
    "createdAt": "2026-05-19T10:30:00"
  }
]
```

**Status codes**

| Code | Meaning |
|---|---|
| 200 OK | Success, may be an empty array |
| 401 Unauthorized | Missing or invalid `X-API-Key` |

---

### DELETE /api/v1/auth/keys/{id} — Revoke an API key

**Request headers**

| Header | Required | Value |
|---|---|---|
| X-API-Key | Yes | A valid API key |

**Path parameter:** `id` — UUID of the key to revoke.

**Response body (200 OK)**

```json
{ "message": "API key revoked successfully" }
```

**Status codes**

| Code | Meaning |
|---|---|
| 200 OK | Key revoked |
| 401 Unauthorized | Missing or invalid `X-API-Key` |
| 404 Not Found | Key ID does not exist |

---

### GET /api/v1/auth/validate — Validate an API key

**Request headers**

| Header | Required | Value |
|---|---|---|
| X-API-Key | Yes | The key to validate |

**Response body (200 OK)**

```json
{ "valid": true, "userId": "3fa85f64-5717-4562-b3fc-2c963f66afa6" }
```

**Status codes**

| Code | Meaning |
|---|---|
| 200 OK | Key is valid and active |
| 401 Unauthorized | Key is missing, not found, or inactive |

---

## Document Service (`/api/v1/documents`)

All document-service endpoints are available under `/api/v1/documents` through the gateway.

---

### GET /api/v1/documents — List all documents

**Request headers**

| Header | Required | Value |
|---|---|---|
| X-API-Key | Yes | A valid API key |

**Request body:** None.

**Response body (200 OK)** — JSON array.

| Field | Type | Description |
|---|---|---|
| id | UUID string | Unique document identifier |
| title | string | Document title |
| fileName | string | Original filename |
| fileType | string | `PDF`, `PPTX`, or `TXT` |
| fileSize | number | File size in bytes |
| processingStatus | string | `PENDING`, `PROCESSING`, `COMPLETED`, or `FAILED` |
| createdAt | string | ISO-8601 datetime |

```json
[
  {
    "id": "a1b2c3d4-0000-1111-2222-333344445555",
    "title": "Lecture 3 — Neural Networks",
    "fileName": "lecture3.pdf",
    "fileType": "PDF",
    "fileSize": 2048000,
    "processingStatus": "COMPLETED",
    "createdAt": "2026-05-18T14:22:00"
  }
]
```

**Status codes**

| Code | Meaning |
|---|---|
| 200 OK | Success (may be an empty array) |
| 401 Unauthorized | Missing or invalid `X-API-Key` |

---

### POST /api/v1/documents/upload — Upload a file

**Request headers**

| Header | Required | Value |
|---|---|---|
| X-API-Key | Yes | A valid API key |
| Content-Type | Yes | `multipart/form-data` |

**Request body (multipart form)**

| Part | Type | Required | Description |
|---|---|---|---|
| file | binary | Yes | The document file (PDF, PPTX, or TXT) |

**Response body (200 OK)**

```json
{
  "fileName": "lecture3.pdf",
  "fileUrl": "/uploads/a1b2c3d4-lecture3.pdf",
  "fileSize": 2048000,
  "fileType": "PDF"
}
```

**Status codes**

| Code | Meaning |
|---|---|
| 200 OK | File stored; response contains path and metadata |
| 400 Bad Request | No file in request, or unsupported file type |
| 401 Unauthorized | Missing or invalid `X-API-Key` |

---

### POST /api/v1/documents — Create a document record

**Request headers**

| Header | Required | Value |
|---|---|---|
| X-API-Key | Yes | A valid API key |
| Content-Type | Yes | `application/json` |

**Request body**

| Field | Type | Required | Description |
|---|---|---|---|
| title | string | Yes | Human-readable document title |
| fileName | string | Yes | Filename returned by the upload step |
| fileType | string | Yes | `PDF`, `PPTX`, or `TXT` |
| fileSize | number | Yes | File size in bytes |
| fileUrl | string | Yes | Path returned by the upload step |

```json
{
  "title": "Lecture 3 — Neural Networks",
  "fileName": "lecture3.pdf",
  "fileType": "PDF",
  "fileSize": 2048000,
  "fileUrl": "/uploads/a1b2c3d4-lecture3.pdf"
}
```

**Response body (201 Created)**

```json
{
  "id": "a1b2c3d4-0000-1111-2222-333344445555",
  "title": "Lecture 3 — Neural Networks",
  "fileName": "lecture3.pdf",
  "fileType": "PDF",
  "fileSize": 2048000,
  "processingStatus": "PENDING",
  "createdAt": "2026-05-19T10:00:00"
}
```

**Status codes**

| Code | Meaning |
|---|---|
| 201 Created | Document record created; processing queued |
| 400 Bad Request | Missing required fields |
| 401 Unauthorized | Missing or invalid `X-API-Key` |

---

### GET /api/v1/documents/{id} — Get a single document

**Request headers**

| Header | Required | Value |
|---|---|---|
| X-API-Key | Yes | A valid API key |

**Path parameter:** `id` — UUID of the document.

**Response body (200 OK)**

```json
{
  "id": "a1b2c3d4-0000-1111-2222-333344445555",
  "title": "Lecture 3 — Neural Networks",
  "fileName": "lecture3.pdf",
  "fileType": "PDF",
  "fileSize": 2048000,
  "processingStatus": "COMPLETED",
  "createdAt": "2026-05-18T14:22:00"
}
```

**Status codes**

| Code | Meaning |
|---|---|
| 200 OK | Document found |
| 401 Unauthorized | Missing or invalid `X-API-Key` |
| 404 Not Found | No document with that UUID |

**Error example (404):**
```json
{ "error": "Document not found: a1b2c3d4-0000-1111-2222-333344445555" }
```

---

### DELETE /api/v1/documents/{id} — Delete a document

**Request headers**

| Header | Required | Value |
|---|---|---|
| X-API-Key | Yes | A valid API key |

**Path parameter:** `id` — UUID of the document.

**Response:** `204 No Content` — empty body.

**Status codes**

| Code | Meaning |
|---|---|
| 204 No Content | Document deleted |
| 401 Unauthorized | Missing or invalid `X-API-Key` |
| 404 Not Found | No document with that UUID |

---

## AI Service (`/api/v1/ai`)

Interactive documentation (Swagger UI): `https://ai-service-learnia.2.rahtiapp.fi/docs`

---

### POST /api/v1/ai/analyze — Trigger AI analysis for a document

Sends the document's extracted text to the LLM and stores a summary, key concepts list, and flashcard set.

**Request headers**

| Header | Required | Value |
|---|---|---|
| X-API-Key | Yes | A valid API key |
| Content-Type | Yes | `application/json` |

**Request body**

| Field | Type | Required | Description |
|---|---|---|---|
| document_id | UUID string | Yes | ID of the document to analyse |

```json
{ "document_id": "a1b2c3d4-0000-1111-2222-333344445555" }
```

**Response body (200 OK)**

```json
{
  "document_id": "a1b2c3d4-0000-1111-2222-333344445555",
  "summary": "Neural networks are computational models inspired by the brain...",
  "key_concepts": [
    "Perceptron",
    "Backpropagation",
    "Activation functions",
    "Gradient descent"
  ],
  "flashcards": [
    { "question": "What is a perceptron?", "answer": "The simplest neural network unit, computing a weighted sum of inputs." },
    { "question": "What does backpropagation compute?", "answer": "The gradient of the loss function with respect to each weight." }
  ]
}
```

**Status codes**

| Code | Meaning |
|---|---|
| 200 OK | Analysis complete; materials stored and returned |
| 400 Bad Request | Missing `document_id` or document has no extracted text |
| 401 Unauthorized | Missing or invalid `X-API-Key` |
| 404 Not Found | Document ID does not exist |
| 500 Internal Server Error | LLM API error |

---

### GET /api/v1/ai/materials/{document_id} — Retrieve AI materials

**Request headers**

| Header | Required | Value |
|---|---|---|
| X-API-Key | Yes | A valid API key |

**Path parameter:** `document_id` — UUID of the document.

**Response body (200 OK)** — same shape as the `/analyze` response.

**Status codes**

| Code | Meaning |
|---|---|
| 200 OK | Materials found and returned |
| 401 Unauthorized | Missing or invalid `X-API-Key` |
| 404 Not Found | No materials exist for this document |

**Error example (404):**
```json
{ "detail": "No materials found for document a1b2c3d4-0000-1111-2222-333344445555" }
```

---

### DELETE /api/v1/ai/materials/{document_id} — Delete AI materials

**Request headers**

| Header | Required | Value |
|---|---|---|
| X-API-Key | Yes | A valid API key |

**Response body (200 OK)**

```json
{ "message": "Materials deleted for document a1b2c3d4-0000-1111-2222-333344445555" }
```

**Status codes**

| Code | Meaning |
|---|---|
| 200 OK | Materials deleted |
| 401 Unauthorized | Missing or invalid `X-API-Key` |
| 404 Not Found | No materials for that document |

---

## Export Service (`/export`)

---

### GET /export/{document_id}?format= — Download study materials as a file

**Request headers**

| Header | Required | Value |
|---|---|---|
| X-API-Key | Yes | A valid API key |

**Path parameter:** `document_id` — UUID of the document.

**Query parameter:** `format` — one of `markdown`, `anki`, or `text`.

**Example request**

```http
GET /export/a1b2c3d4-0000-1111-2222-333344445555?format=markdown HTTP/1.1
Host: export-service-learnia.2.rahtiapp.fi
X-API-Key: dev-api-key-1-abc123
```

**Response headers (200 OK)**

| Header | Value |
|---|---|
| Content-Type | `text/markdown` (markdown) · `text/plain` (anki, text) |
| Content-Disposition | `attachment; filename="materials-{id}.md"` |

**Response body** — the file bytes (markdown text, Anki TSV, or plain text).

**Status codes**

| Code | Meaning |
|---|---|
| 200 OK | File returned as download |
| 400 Bad Request | Unknown `format` value |
| 401 Unauthorized | Missing or invalid `X-API-Key` |
| 404 Not Found | No AI materials exist for this document |

**Error example (400):**
```json
{ "detail": "Unsupported format 'csv'. Supported: markdown, anki, text" }
```

---

## Processing Service (`/api/v1/processing`)

---

### POST /api/v1/processing/process — Extract text from a document file

**Request headers**

| Header | Required | Value |
|---|---|---|
| Content-Type | Yes | `multipart/form-data` |

**Request body (multipart form)**

| Part | Type | Required | Description |
|---|---|---|---|
| file | binary | Yes | PDF, PPTX, or TXT file to process |

**Response body (200 OK)**

```json
{
  "filename": "lecture3.pdf",
  "file_type": "PDF",
  "chunk_count": 5,
  "chunks": [
    { "index": 0, "text": "Neural networks are computational models...", "char_count": 420 },
    { "index": 1, "text": "The perceptron is the simplest building block...", "char_count": 380 }
  ]
}
```

**Status codes**

| Code | Meaning |
|---|---|
| 200 OK | Text extracted and chunked |
| 400 Bad Request | Unsupported file type or empty file |
| 422 Unprocessable Entity | No file attached |
# Web API deployment

**NOTE: This section might have some changes along the course, please stay tunned to possible modifications. They will be discussed in Discord / Lovelace**


## Deployment architecture
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide an architecture diagram of the system ready for production deployment, including all the different components as well as their connections. 


</bloquote>

</details>

---

### Deployment architecture diagram

```mermaid
flowchart TB
    Client(["🖥  TUI Client\nclient-tui"])
    GroqAPI(["🤖  Groq LLM API\nexternal"])

    subgraph Rahti ["☁  CSC Rahti 2 — OpenShift 4  (learnia namespace)"]
        Route["OpenShift Route\nTLS edge termination\nhttps://gateway-learnia.2.rahtiapp.fi"]

        subgraph GatewayLayer ["Routing & Discovery"]
            GW["Spring Cloud Gateway\n:8080"]
            Eureka["Eureka Registry\n:8761"]
        end

        subgraph JavaServices ["Java / Spring Boot"]
            Auth["Auth Service\n:8085"]
            DocSvc["Document Service\n:8084"]
        end

        subgraph PythonServices ["Python / FastAPI"]
            ProcSvc["Processing Service\n:8002"]
            AISvc["AI Service\n:8003"]
            ExportSvc["Export Service\n:8004"]
        end

        subgraph Infra ["Infrastructure"]
            PG[("PostgreSQL\n:5432")]
            MQ[("RabbitMQ\n:5672")]
            Redis[("Redis\n:6379")]
            PVC[("uploads-pvc\nshared block storage")]
        end
    end

    %% External traffic
    Client  -->|"HTTPS"| Route
    Route   --> GW

    %% Gateway routing
    GW -->|"/api/v1/auth/**"| Auth
    GW -->|"/api/v1/documents/**"| DocSvc
    GW -->|"/api/v1/ai/**"| AISvc
    GW -->|"/export/**"| ExportSvc

    %% Service discovery
    GW      <-->|"service discovery"| Eureka
    Auth    <-->|"register"| Eureka
    DocSvc  <-->|"register"| Eureka

    %% Document pipeline
    DocSvc  -->|"store metadata"| PG
    DocSvc  -->|"write file"| PVC
    DocSvc  -->|"publish job"| MQ
    MQ      -->|"consume job"| ProcSvc
    ProcSvc -->|"read file"| PVC
    ProcSvc -->|"status callback"| DocSvc

    %% AI & Export
    AISvc     -->|"LLM request"| GroqAPI
    ExportSvc -->|"fetch materials"| AISvc
    ExportSvc -->|"validate key"| Auth

    %% Auth / Redis
    Auth    -.->|"token blacklist\n(prepared)"| Redis
```

**Component roles:**

| Component | Type | Role |
|---|---|---|
| OpenShift Route | Ingress | TLS edge termination; single public HTTPS entry point |
| Spring Cloud Gateway | Spring Boot | Routes requests to backend services by URL prefix; registered with Eureka |
| Eureka Registry | Spring Boot | Service registry; Gateway resolves service names dynamically |
| Auth Service | Spring Boot | Manages and validates API keys; used by Gateway and Python services for auth |
| Document Service | Spring Boot | Stores document metadata in PostgreSQL, uploads files to shared PVC, publishes processing jobs to RabbitMQ |
| Processing Service | FastAPI | Consumes RabbitMQ jobs, extracts text from PDF/PPTX/TXT, sends HTTP status callback to Document Service |
| AI Service | FastAPI | Calls Groq LLM API with extracted text; stores summary, key concepts, and flashcards |
| Export Service | FastAPI | Fetches AI materials and converts them to Markdown, Anki TSV, or plain text |
| PostgreSQL | Database | Persistent storage for document records and API keys |
| RabbitMQ | Message broker | Decouples document upload from text processing (async pipeline) |
| Redis | Cache / store | Token blacklist for revoked API keys (deployed; wired to auth-service) |
| uploads-pvc | Shared storage | ReadWriteOnce PVC shared by Document Service (writer) and Processing Service (reader) |
| Groq LLM API | External service | Provides LLM inference (OpenAI-compatible, free tier) |

**Verified live health endpoints:**

| Service | Health URL | Status |
|---|---|---|
| API Gateway | `https://gateway-learnia.2.rahtiapp.fi/actuator/health` | `{"status":"UP"}` |
| Document service | `https://document-service-learnia.2.rahtiapp.fi/actuator/health` | `{"status":"UP"}` |
| Auth service | `https://auth-service-learnia.2.rahtiapp.fi/actuator/health` | `{"status":"UP"}` |
| AI service | `https://ai-service-learnia.2.rahtiapp.fi/health` | `{"status":"healthy"}` |

---

### Tools description

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
List all components you are using and a description of the role and functionality that this component has in the system. Explain why this component is necessary for and list alternatives. 

</bloquote>

</details>

---

The Learnia deployment uses several tools and frameworks, each with a specific role in the system.

Spring Cloud Gateway is used as the single entry point for external HTTP traffic. It routes incoming requests to the correct backend services based on URL path and centralizes concerns such as routing and CORS handling. This is necessary because the system is built as multiple backend services and needs one public access point instead of exposing each service separately. Possible alternatives include NGINX, Kong, or Traefik.

Spring Cloud Eureka is used as the service registry for the Spring Boot services. Services register themselves on startup, and the gateway uses load-balanced service names to discover them dynamically. This is necessary because it avoids hardcoded service addresses inside the cluster and supports a cleaner microservice architecture. Possible alternatives include Consul or relying only on Kubernetes-native service discovery.

Spring Boot is used for the Java backend services, especially the gateway, Eureka server, and document-service. It provides the core framework for implementing the Java microservices and integrates well with cloud deployment and embedded server support. It is necessary because the current backend is designed around Spring. Possible alternatives include Quarkus or Micronaut.

The document-service is the main Java business service in the deployed flow. It handles document upload, stores metadata in PostgreSQL, publishes processing jobs to RabbitMQ, and exposes the status update endpoint used by the processing-service. This service is necessary because it coordinates the full document-processing workflow.

Python with FastAPI is used for the processing-service. This service consumes RabbitMQ messages, reads uploaded files, extracts text from files such as PDF, PPTX, and TXT, chunks the extracted content, and sends an HTTP callback to update document status. This is necessary because Python has strong libraries for document parsing and text processing. Possible alternatives include Flask or Django REST Framework.

PostgreSQL is used as the relational database for storing document metadata and processing status. It is necessary because the system needs structured persistent storage for uploaded document records. Possible alternatives include MySQL or MariaDB.

RabbitMQ is used as the asynchronous message broker between document-service and processing-service. The document-service publishes processing jobs, and the processing-service consumes them over AMQP. This is necessary because document processing should happen asynchronously instead of blocking the upload request. Possible alternatives include Apache Kafka or Redis Streams.

The uploads PersistentVolumeClaim, named uploads-pvc, is used as shared file storage between document-service and processing-service. Uploaded files are written by document-service and later read by processing-service from the same mounted path. This is necessary because both services need access to the same file after upload. Possible alternatives include object storage such as S3-compatible storage, OpenStack Swift, or NFS.

CSC Rahti 2 with OpenShift 4 is the cloud deployment platform used for the project. It manages container scheduling, restarts, internal networking, persistent volumes, services, and the public route with TLS. It is necessary because the deliverable requires a live cloud deployment. Possible alternatives include Kubernetes on another cloud provider, AWS ECS, or Google Cloud Run.

Docker is used to package each service into a container image together with its runtime dependencies. This is necessary because the deployment platform runs workloads as containers and because Docker makes the runtime environment reproducible across local and cloud setups. A possible alternative is Podman.

The OpenShift Route is used as the public HTTPS entry point for the deployed gateway. It provides external access and TLS edge termination without requiring a separately managed external reverse proxy. This is necessary because the API must be publicly reachable in the cloud. Possible alternatives include Kubernetes Ingress or an NGINX reverse proxy.

For the application server layer, the Java services run with Spring Boot’s embedded Tomcat. This is an appropriate choice because it allows each Java microservice to run independently without requiring a separate standalone Java application server. Alternatives include Jetty or Undertow.

The Python processing-service runs through its Python application server/runtime for FastAPI. This is necessary to expose the processing endpoints and support the callback and service logic. Alternatives include Gunicorn with Uvicorn workers or Hypercorn.

For monitoring and control, OpenShift itself provides the main operational tooling. Pod status, readiness, liveness, rollout state, restart behavior, logs, and debugging were managed through the platform and the oc command-line tool. This is necessary because the deployment must be monitored and controlled after release. Alternatives in a VM-based setup would include supervisor, systemd, or other service managers.

---

## Monitor and Control System

The Learnia deployment uses a layered monitoring and control approach combining OpenShift-native tooling, Spring Boot Actuator, and FastAPI health endpoints.

### Health endpoints (liveness and readiness probes)

Every service exposes a health endpoint that OpenShift uses for its liveness and readiness probes. A pod that fails its liveness probe is automatically restarted; a pod that fails its readiness probe is removed from the load-balancer until it recovers.

| Service | Health endpoint | Live response |
|---|---|---|
| API Gateway | `https://gateway-learnia.2.rahtiapp.fi/actuator/health` | `{"status":"UP","groups":["liveness","readiness"]}` |
| Document service | `https://document-service-learnia.2.rahtiapp.fi/actuator/health` | `{"status":"UP","groups":["liveness","readiness"]}` |
| Auth service | `https://auth-service-learnia.2.rahtiapp.fi/actuator/health` | `{"status":"UP","groups":["liveness","readiness"]}` |
| AI service | `https://ai-service-learnia.2.rahtiapp.fi/health` | `{"status":"healthy","service":"ai-service"}` |
| Processing service | `/api/v1/processing/health` (internal) | `{"status":"healthy"}` |
| Export service | `/health` (internal) | `{"status":"healthy"}` |

### OpenShift `oc` CLI — operational control

All runtime operations are performed via the `oc` command-line tool against the `learnia` namespace:

```bash
# Check live pod status for all services
oc get pods -n learnia

# Stream logs from a specific deployment
oc logs -f deployment/document-service -n learnia

# Roll out a new image (e.g. after a docker push)
oc rollout restart deployment/ai-service -n learnia

# Watch rollout progress
oc rollout status deployment/ai-service -n learnia

# Rotate a secret environment variable (e.g. AI API key)
oc set env deployment/ai-service OPENAI_API_KEY=new-key -n learnia

# List all env vars for a deployment
oc set env deployment/ai-service --list -n learnia
```

### OpenShift web console

The CSC Rahti 2 web console (`https://console-openshift-console.apps.2.rahti.csc.fi`) provides:
- Real-time per-pod CPU and memory graphs
- Event timeline (crash loops, OOM kills, failed probes)
- One-click rollout restart and pod scale controls
- Build and deployment history

### Spring Boot Actuator sub-endpoints

| Endpoint | Purpose |
|---|---|
| `/actuator/health/liveness` | OpenShift liveness probe — is the JVM alive? |
| `/actuator/health/readiness` | OpenShift readiness probe — are DB and RabbitMQ connections healthy? |
| `/actuator/info` | Build version and Git commit metadata |

---

## Deployment

<details>
<summary>
:computer: Content that must be included in this section
</summary>

<bloquote>
You must deploy the Wep API in environment similar to the one proposed in Exercise 3 and show that is working
&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
<strong>The code repository must contain: </strong>
<ol>
	<li>Scripts needed to setup the environment and deploy the web apit&nbsp;</li>
	<li>Software needed to create and maintain the certificates </li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>List of components that must be installed</li>
			<li>How to setup the environment</li>
			<li>How to deploy the web api into the environment</li>
			<li>How to run the different tests to check that your environment is properly configure</li>
		</ul>
	</li>
</ol>
<strong> Should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or created by AI.</strong>
</bloquote>

</details>

---

The Learnia API is deployed and publicly accessible on CSC Rahti 2 (OpenShift 4). All deployment manifests are in the `rahti/` directory of the repository.

**Live public endpoints:**

| Service | Public URL |
|---|---|
| API Gateway (main entry point) | `https://gateway-learnia.2.rahtiapp.fi` |
| Document service | `https://document-service-learnia.2.rahtiapp.fi` |
| Auth service | `https://auth-service-learnia.2.rahtiapp.fi` |
| AI service (+ Swagger UI at `/docs`) | `https://ai-service-learnia.2.rahtiapp.fi` |

**Verifying the deployment is running:**

```bash
# Gateway health — returns {"status":"UP","groups":["liveness","readiness"]}
curl https://gateway-learnia.2.rahtiapp.fi/actuator/health

# AI service health — returns {"status":"healthy","service":"ai-service"}
curl https://ai-service-learnia.2.rahtiapp.fi/health

# Auth service health — returns {"status":"UP","groups":["liveness","readiness"]}
curl https://auth-service-learnia.2.rahtiapp.fi/actuator/health

# List documents (requires a valid API key)
curl -H "X-API-Key: <your-key>" https://gateway-learnia.2.rahtiapp.fi/api/v1/documents
```

**Deploying to Rahti from scratch:**

```bash
# 1 — Log in
oc login https://api.2.rahti.csc.fi:6443

# 2 — Create namespace
oc new-project learnia

# 3 — Apply secrets (fill values in rahti/00-secrets.yaml first)
oc apply -f rahti/00-secrets.yaml

# 4 — Apply all manifests
oc apply -f rahti/

# 5 — Confirm pods are running
oc get pods -n learnia
```

All Dockerfiles, Kubernetes/OpenShift YAML manifests, and secrets template are in the `rahti/` directory of the repository: https://github.com/AriaAyoubi/Learnia/tree/main/rahti

---

# Use of AI

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 
We used Claude Code as a coding assistant during this deliverable. It helped with writing parts of the wiki documentation and generating the architecture diagram. All content was reviewed and adjusted by us before publishing.


# Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
| API documentation, deployment architecture diagram, and wiki completion | Seyedehsahar Fatemi Abhari | 14h |
| CSC Rahti deployment, debugging, and tools description | Seyedehsahar Fatemi Abhari | 13h |
| Code review and endpoint testing | Amirhossein Ayoubi Khosroshahi | 15h |
| Deployment verification and monitoring setup | Amirhossein Ayoubi Khosroshahi | 12h |
