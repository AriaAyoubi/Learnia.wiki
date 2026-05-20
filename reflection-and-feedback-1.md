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

Seyedehsahar Fatemi Abhari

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

There are several improvements I would prioritise if the project continued.

**Pagination and filtering on collection endpoints.** Right now `GET /documents` returns every document the user has ever uploaded, and `GET /api/v1/auth/keys` returns every key. As the number of documents grows this becomes slow and wastes bandwidth. Adding `?page=0&size=20` query parameters and returning a standard envelope (`{ "data": [...], "total": N, "page": P }`) would make the API much more usable at scale.

**HATEOAS links.** Each resource response currently contains only raw data — there are no `_links` to related actions. For example, the document response could include a `self` link, an `analyze` link pointing to the AI endpoint, and a `delete` link. This would let the TUI client (and any future web client) discover available transitions without hard-coding URLs, which is closer to the Richardson Maturity Model level 3.

**Refresh tokens / short-lived keys.** The current authentication model issues permanent API keys that stay valid until manually revoked. A more secure design would issue short-lived tokens (e.g. 24-hour JWTs) alongside a refresh token, so a leaked key expires quickly on its own. This is especially important because we display the plaintext key only once — if a user loses it, there is no recovery path.

**File storage outside the cluster.** Documents are currently stored on a shared PVC inside the Rahti cluster. This works for a single replica but will break if the document service scales horizontally, because the second pod will not see files written by the first. Moving uploads to object storage (e.g. S3 or MinIO) would decouple file persistence from pod lifecycle and make the service truly stateless at the infrastructure level too.

**Rate limiting.** The API has no protection against abusive clients sending hundreds of requests per second. A token-bucket rate limiter at the API gateway (Spring Cloud Gateway) would protect the downstream services and is a standard production requirement.

**TUI improvements.** The terminal client currently blocks briefly while uploading large files even though the call is wrapped in `asyncio.to_thread`. Adding a visible progress bar using Textual's `ProgressBar` widget would give clearer feedback. The login screen also hard-codes the service base URLs — an interactive settings screen where the user can point the client at a local development stack would make the TUI more useful for contributors.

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

Looking back, the biggest thing I would change is **starting with a shared integration environment earlier**. For most of the project each service was developed and tested in isolation. The problems that took the most time to debug — the shared PVC path mismatch between the document service and the processing service, the RabbitMQ message format disagreement, and the authentication header forwarding in the export service — only surfaced when all services were running together. If we had set up a single `docker-compose.yml` with all services from the very first deadline, those integration bugs would have been caught a week earlier.

I would also **define the inter-service contract (request/response JSON shapes) as an OpenAPI spec before writing any code**, rather than after. We spent time fixing mismatches because the document service and the processing service had independently chosen different field names for the same concept. A shared spec file committed to the repository would have prevented that entirely.

On the deployment side, I underestimated how much time Rahti-specific constraints would take. OpenShift does not allow containers to run as root by default, and some of our base images assumed root access. I would build all Docker images from the start with a non-root user (`USER 1001`) to avoid that friction later.

Finally, I wish I had written **more unit tests for the document service controller** early on. The controller was refactored twice during the project and each time I had to manually re-test the endpoints in Swagger. A proper test suite with MockMvc would have caught regressions automatically and saved time.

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

**Most difficult parts:**

The hardest part of the project was getting the **file-sharing pipeline between the document service and the processing service to work correctly on Rahti**. Both services share a PVC, but when the document service wrote a file to `/app/uploads/filename.pdf` and sent that path to RabbitMQ, the processing service tried to open it as `/uploads/filename.pdf` (without the `/app` prefix). The file existed on the volume but at a different path from the consumer's perspective. Diagnosing this required reading container logs, `oc exec`-ing into the pods to inspect the filesystem manually, and tracing the message payload through RabbitMQ. Once the root cause was clear the fix was a one-line path normalisation in the processing service, but finding it took several hours.

The second major difficulty was a **Java version incompatibility in the test suite**. The auth service and document service use Spring Boot 3 with Java 17 as the target, but the development environment on one machine had Java 25 installed. Mockito's subclass proxying mechanism is blocked by the Java 25 module system, which caused every unit test that mocked a Spring bean to fail with an `InaccessibleObjectException`. Switching the JVM to Java 17 for the test run fixed it, but understanding why took time because the error message pointed at Mockito internals rather than the Java version.

A third challenge was the **switch from OpenAI to Groq** mid-project. The OpenAI API requires billing, which we wanted to avoid. Groq offers an OpenAI-compatible endpoint for free, so the switch was technically simple (changing `base_url` in the client constructor), but it required adjusting prompt formatting because the Groq-hosted model occasionally returned the JSON wrapped in a markdown code fence rather than bare JSON, which broke the parser. Adding a pre-parse stripping step resolved it.

**Easiest parts:**

The export service was the smoothest component to build. FastAPI's automatic request validation and the simplicity of the formatter functions (`to_markdown`, `to_anki_csv`, `to_plain_text`) meant the service went from design to passing tests in a single afternoon. The clear single responsibility — receive a document ID, fetch materials, format, return bytes — kept the code focused and easy to reason about.

Setting up the TUI login screen with Textual was also straightforward. The framework's widget model and CSS-like styling made it easy to produce a clean terminal UI quickly, and the `@work()` decorator handled threading without requiring manual thread management.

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

**What worked well:**

The deadline-driven structure of the course was genuinely helpful. Breaking the project into five incremental deliverables — data model, API design, implementation, documentation, client — forced the team to make concrete decisions at each stage instead of leaving everything to the last week. The wiki format for documentation also worked better than I expected; having a living document alongside the code made it easier to keep the documentation up to date.

The freedom to choose the technology stack was motivating. Being able to combine Java/Spring Boot with Python/FastAPI in the same project reflected how real-world microservice teams work, and it gave me practical experience with both ecosystems.

**What could be improved:**

The feedback loop between submissions and graded results felt slow. When a deadline received a grade, the comments were sometimes brief enough that it was not immediately clear what change would fix the deduction. More specific feedback — for example, pointing to a specific endpoint path or a specific section of the wiki — would make it easier to act on the comments before the next deadline.

I also think the course would benefit from **one optional exercise session focused specifically on deployment**. Deploying to Rahti/OpenShift introduced a set of platform-specific constraints (non-root containers, OpenShift security context, PVC mount paths, Route vs Service objects) that are not covered in the lecture material and took significant time to figure out from documentation alone. Even a short walkthrough of a minimal two-service deployment on Rahti would have saved the whole class a lot of trial-and-error.

Finally, the wiki template for the API documentation section could be updated to explicitly ask for a deployed-and-accessible URL alongside the documentation. Several groups (including ours early on) focused on writing the documentation but left the live deployment for last, which created a scramble. Making the live URL a named deliverable from the start would help.

---

# Use of AI

**AI is forbidden in this section**
