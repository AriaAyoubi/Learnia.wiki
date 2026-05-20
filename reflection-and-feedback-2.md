# Important information for final deadline


:bangbang:&nbsp;&nbsp;**This chapter should be completed by final deadline** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

**Each student should complete one different reflection section**

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section we would like that you reflect about the work you have done during the course.
<h3>SECTION GOALS:</h3>
<ul>
	<li>Reflect about own learning</li>
	<li>Feedback on course instruction</li>
</ul>
Reflection is individual, so each student must fill his/her own reflection section. 

</bloquote>

</details>


---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing the Analysis and Reflection section. More information in Lovelace return box for Final deadline.
</bloquote>

</details>

---

# Analysis and reflection

## Student name
---

Amirhossein Ayoubi Khosroshahi

---
## Future Work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain how you would improve your RESTful API and your client application. Try to develop the ideas, and explain why each improvement is needed

</bloquote>

</details>

---

The most immediate improvement would be completing the **question-service and quiz-service**, which currently exist only as stubs. The database schemas are already defined, so the next step is implementing the CRUD endpoints and connecting them to the AI-generated flashcards stored in the content-service — this would close the loop between uploading a document and actually studying from it.

A second important improvement is wiring **vector embeddings** into the processing pipeline. The content-service already has an `embeddings` table with a `vector(1536)` column and a pgvector IVFFlat index, but the processing-service never calls OpenAI's embedding API to populate it. Adding this would enable semantic search over document chunks, making the AI responses far more accurate than the current approach of simply truncating the first 12,000 characters.

On the security side, API keys currently have no expiry date. Adding an `expires_at` column and a key rotation flow would make the auth model production-ready. The key creation endpoint (`POST /api/v1/auth/keys`) is also completely open — intentional for development bootstrapping but would need to be restricted for a real deployment.

---

## Lessons learnt
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Discuss in this section the things that you would have done differently if you started the project after this course ends.

</bloquote>

</details>

---

The biggest lesson was to **design the async pipeline on paper before writing any code**. The document processing flow involves six services communicating across HTTP, AMQP, and a shared filesystem. We discovered mismatches only at integration testing: the RabbitMQ queue name was `document.processing` in the Java publisher but `document_processing` (underscore) in the Python consumer's default config, and the file path stored in the database used `/uploads/...` while the Docker volume mounted at `/app/uploads/...`. These were easy fixes but cost time because we caught them late. A sequence diagram specifying every field name, URL, and path convention upfront would have prevented this entirely.

I would also **set up the Rahti deployment environment early**. We encountered the ARM64/AMD64 architecture mismatch when pushing Docker images to CSC Rahti 2 only near the deadline, because development happened on Apple Silicon Macs. Running one deployment mid-project would have revealed infrastructure constraints — like ReadWriteOnce PVC requiring pod affinity — while there was still time to address them calmly.

Finally, I would write tests in parallel with implementation. Several Python relative import bugs (`.processors` instead of `..processors`) were only caught during test writing, not during development.

---



## Comments about the project
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Comment where you encountered the main difficulties while doing your project work. Discuss about the easiest/most difficult parts of the project. Provide convincing statements.

</bloquote>

</details>

---

The most difficult part was the **asynchronous document processing pipeline**. The challenge was not any individual component — RabbitMQ, pdfplumber, tiktoken, and httpx are all straightforward in isolation. The difficulty was that the pipeline spans two programming languages, three services, a message queue, and a shared filesystem volume. A failure anywhere — a wrong field name in the JSON message, a path mismatch between containers, a Python import error — produces a silent `FAILED` status with minimal information about where the breakdown occurred. Learning to add structured logging at each stage so failures could be traced was something I wish I had done from the start.

The **easiest part was the export service**. The scope was clearly defined: fetch JSON from the ai-service, convert to one of three text formats, return as a file download. No database, no message queues, no cross-service state. The three formatters (Markdown, Anki TSV, plain text) were easy to implement and test in isolation. Having a well-scoped, self-contained component was a good counterbalance to the complexity of the main pipeline.

---

## Comments about the course
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Make sincere comments about the course. How this course could be improved? What should be changed? What should not be changed?


</bloquote>

</details>

---

The incremental deadline structure worked well — having to deliver a working API before adding the client forced design decisions to be made explicitly rather than discovered by accident during coding.

The area most in need of improvement is the **CSC Rahti deployment guidance**. The provided materials covered the basic steps but did not go deep enough for students without prior Kubernetes or OpenShift experience. We ran into issues that were not documented anywhere: the registry requires images to be mirrored because nodes have limited Docker Hub access, ReadWriteOnce persistent volumes can only be mounted by a single node which forces pod affinity configuration, and the ARM64/AMD64 architecture mismatch when building on Apple Silicon was only discovered at deployment time. A more complete worked example — taking a multi-container application from Docker Compose all the way to running on Rahti — would save a lot of time that was spent on infrastructure debugging instead of actual development.

What should remain unchanged is the freedom to choose the technology stack. Being able to mix Java/Spring Boot and Python/FastAPI — and making them communicate — reflects how real backend systems are built and made the project genuinely interesting. The incremental deadline structure should also stay as it is, since it forced good design and documentation habits throughout the course.

---

# Use of AI

**AI is forbidden in this section**
