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


:pencil2: <em>Put the link to your API documentation here</em>

API documentation is not yet available as a generated Swagger/OpenAPI endpoint. For endpoint details, refer to the controller source code:
https://github.com/AmirhosseinAyoubi/Learnia/tree/feat/document/spring-boot-services/learnia-document-service/src/main/java/com/learnia/document/web
Processing-service routes:  
https://github.com/AmirhosseinAyoubi/Learnia/tree/feat/document/python-services/processing-service/src/routers

**Base URL (production):** `https://gateway-learnia.2.rahtiapp.fi`  
**Media type:** `application/json` for all request and response bodies  
**Authentication:** `X-API-Key` header required on all protected endpoints

---

## Document Service

All document-service endpoints are available under the path prefix `/api/v1/documents` through the gateway, routed internally to `document-service:8084/documents`.

---

### GET /api/v1/documents

**Purpose:** Retrieve a list of all documents in the system.

**Request headers**

| Header | Required | Value |
|---|---|---|
| X-API-Key | Yes | A valid API key |
| Accept | No | `application/json` (default) |

**Request body**  
None.

**Response headers**

| Header | Value |
|---|---|
| Content-Type | `application/json` |

**Response body**  
JSON array of document objects.

| Field | Type | Description |
|---|---|---|
| id | UUID string | Unique document identifier |
| title | string | Document title |
| fileName | string | Original filename |
| fileType | string | File type, for example `pdf`, `pptx`, or `txt` |
| fileSize | number | File size in bytes |
| fileUrl | string | Absolute path to the file on the server |
| processingStatus | string | `PENDING`, `PROCESSING`, `COMPLETED`, or `FAILED` |
| createdAt | string | ISO-8601 datetime |

**Status codes**

| Code | Meaning |
|---|---|
| 200 OK | Success, returns array, which may be empty |
| 401 Unauthorized | Missing or invalid `X-API-Key` |
| 500 Internal Server Error | Unexpected server error |

**Example request**

```http

GET /api/v1/documents HTTP/1.1

Host: gateway-learnia.2.rahtiapp.fi

X-API-Key: your-api-key
```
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
<img width="1575" height="1363" alt="image" src="https://github.com/user-attachments/assets/8e7c646b-d408-43dd-a024-2f2b9839668d" />

The Learnia document-processing pipeline is deployed on CSC Rahti 2 (OpenShift 4) in the `learnia` namespace. All external traffic enters through an OpenShift Route with TLS edge termination at `https://gateway-learnia.2.rahtiapp.fi`. The Spring Cloud Gateway routes requests to internal services. The document-service stores metadata in PostgreSQL and publishes processing jobs to RabbitMQ. The processing-service consumes queue messages, reads the uploaded file from the shared persistent volume, extracts and chunks text, and sends an HTTP callback to update the document status. Because the storage setup uses a ReadWriteOnce volume, document-service and processing-service are scheduled onto the same Kubernetes node so they can share the uploads volume. The deployment health endpoint is available at `https://gateway-learnia.2.rahtiapp.fi/actuator/health`, which returns status `UP`.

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

:pencil: *Do not need to write anything here. Deploy your API and include all necessary files in the repository*

---

# Use of AI

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 
ChatGPT was used . It was used to help explain deployment concepts and to write some parts of wiki.


# Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
| API documentation, deployment architecture diagram, tools description, CSC Rahti deployment and debugging, and wiki completion for Deadline 4 | Seyedehsahar Fatemi Abhari | 27 h | 
|||| 
|||| 
|||| 
