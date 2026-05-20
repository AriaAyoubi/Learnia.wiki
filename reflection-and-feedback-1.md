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

The API is missing pagination — right now `GET /documents` returns everything at once, which won't scale. I'd add `?page` and `?size` parameters.

Keys never expire, which is a security risk. I'd add short-lived tokens with a refresh mechanism so leaked keys become useless quickly.

The document upload relies on a shared PVC, so the service can't scale horizontally. Moving files to object storage like MinIO would fix that.

For the TUI, I'd add a proper progress bar for uploads and let users configure the service URLs from a settings screen instead of environment variables.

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

I would set up a shared `docker-compose` with all services from day one. Most of the hard bugs only showed up when everything ran together — by that point they took much longer to fix than they would have earlier.

I'd also agree on the JSON field names between services before writing any code. We had a mismatch between the document service and processing service that cost a few hours to track down.

And I'd write tests for the controller layer earlier. The document service controller was refactored twice and I had to re-test everything manually in Swagger each time.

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

The hardest part was the file path bug between the document service and processing service on Rahti. The document service wrote files under `/app/uploads/` but the processing service was looking for them under `/uploads/`. The fix was one line but finding it took hours of reading logs and exec-ing into pods.

Another painful issue was Java 25 breaking Mockito — all unit tests that mocked Spring beans failed with an `InaccessibleObjectException`. It took a while to figure out the problem was the JVM version, not the tests themselves.

The easiest part was building the export service. The scope was clear and focused, and it went from zero to passing tests in one afternoon.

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

The incremental deadlines were genuinely useful — they forced decisions early and prevented the usual last-minute panic.

The main thing I'd change is the deployment guidance. Rahti/OpenShift has a lot of constraints (non-root containers, PVC behaviour, Route objects) that aren't in the course material, and figuring them out from scratch took a lot of time. Even one exercise session on deploying to Rahti would help a lot.

Grading feedback could also be more specific. Some comments were clear, others were too brief to know exactly what needed fixing.

---

# Use of AI

**AI is forbidden in this section**
