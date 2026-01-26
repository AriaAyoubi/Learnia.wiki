# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course, and some insight into the (imaginary) microservice architecture it will be a part of. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

<h3>Chapter GOALS:</h3>
<ol>
<li>Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API would be used as part of a larger architecture</li>
</ol>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this Chapter. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API description
## Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the API you are going to implement. Also describe the larger imaginary architecture that would exist around that API - while you do not need to implement these other components, they will be helpful in imagining context for your API. Your API will be a component that stores, and offers an interface to, some important data in the larger ecosystem. Think about a larger system, and then take out one key piece to examine - this will be your API.

Describe the API briefly and comment what is the main functionality that it exposes. Focus in the API not in any specific application that is using this API. Take into account that in the end, a Web API is an encapsulated functionality as well as the interface to access that functionality. Remember that your API is just one part of a larger machine. It does not need to do everything. There will be other components in the system to do those things. This course focuses on creating a small API in detail - thinking too big from the start will drown you in work later. 

A really short version of an overview for the RESTful Web API could be: 

<em>"The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] This API could exist as part of an online learning environment system where it is responsible for offering discussion forum features that can be included in other components of the learning environment. For example, a programming task (managed by a different component) can include its own discussion board managed by the discussion forum API[...]"</em>

</bloquote>

</details>

---

:pencil2: *Write your description here*

The Learnia API is a RESTful web service that transforms passive course materials into interactive, AI-powered learning experiences. Students and educators often struggle with extracting meaningful understanding from lengthy lecture slides, PDFs, and dense academic content. This API addresses these challenges by providing intelligent automation services that explain complex concepts, answer questions based on the content, and generate personalized study materials when needed.

The Learnia API serves as the backend intelligence layer in a larger educational technology system. It is designed as a standalone web service that processes uploaded course documents (PDFs, PowerPoint presentations, text files), structures them into searchable text chunks, and provides AI-powered endpoints that clients can consume through standard HTTP methods. While the API handles document processing, content analysis, and AI inference internally, separate client applications—such as web interfaces for students, mobile apps, instructor dashboards, or Learning Management System (LMS) plugins—use these services to provide the actual user experience.

Motivation: Traditional study methods require students to manually create summaries, flashcards, and practice questions, which can be very time-consuming and slow down the learning process. By automating content structuring and providing on-demand AI-generated explanations, the Learnia API enables students to spend more time understanding concepts rather than organizing materials. Instructors can also benefit from the system by seeing which topics students ask about most, which can help them identify difficult areas that may need more explanation or changes in teaching.

The API follows REST architectural principles including resource-based design, stateless communication, and standard HTTP methods. This makes it easy to integrate with existing educational platforms and scalable for use in multiple institutions. The design prioritizes developer experience through consistent URL patterns, comprehensive error responses with proper HTTP status codes, and version-controlled endpoints to prevent breaking changes.

Role in the larger system:
Learnia API is only one component of a larger learning platform. Other components, such as web or mobile clients and LMS systems, will handle user interfaces and authentication. Learnia is responsible for storing learning content, processing documents, and providing AI-based learning services through a standardized web API.



## Main concepts and relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Identify and define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users or other services. This section will be a guideline for choosing your resources to implement in Deadline 3. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

:pencil2: *Write your text here and draw the diagram*

### Core Resources

The Learnia API exposes the following key resources as addressable REST objects:

**1. Course**

Represents an academic course offering (e.g., "Database Systems 2026", "Machine Learning Fundamentals"). Each course is addressable at `/api/v1/courses/{courseId}` and contains metadata including:
- Course title, code, and description
- Instructor information
- Academic term/semester
- Enrollment status

A course serves as a logical container for related documents and tracks all questions and quizzes generated within its scope.

**2. Document**

Represents uploaded course materials such as lecture slides, reading materials, or study notes. Each document is accessible at `/api/v1/documents/{documentId}` and stores:
- Original filename and file type (PDF, PPTX, TXT)
- Upload timestamp and uploader reference
- Processing status (pending, processing, completed, failed)
- Page/slide count and file size
- Parent course reference

Documents are immutable once processed to maintain content integrity.

**3. ContentChunk**

Represents semantically meaningful segments extracted from processed documents. After document upload and analysis, content is automatically split into logical chunks accessible at `/api/v1/chunks/{chunkId}`. Each chunk contains:
- Extracted text content (typically 500-1500 tokens)
- Vector embeddings for semantic similarity search
- Source document and page number references
- Metadata tags (topic, difficulty, content type)

Content chunks enable efficient retrieval for question answering and quiz generation.

**4. Question**

Represents user-submitted questions about course content. Accessible at `/api/v1/questions/{questionId}`, each question stores:
- Question text submitted by the user
- Associated course and/or document context
- AI-generated answer with supporting references
- Source content chunks used for answer generation
- Timestamp, user reference, and upvote count

Questions build a searchable knowledge base of frequently asked topics within each course.

**5. Quiz**

Represents auto-generated assessment materials. Each quiz at `/api/v1/quizzes/{quizId}` contains:
- Quiz metadata (title, description, difficulty level)
- Collection of quiz items (questions with multiple-choice options)
- Correct answers and detailed explanations
- Source content chunks used for generation
- Target course or document scope

Quizzes can be generated from specific content chunks, entire documents, or course-wide topics.

**6. User**

Represents authenticated platform users (students, instructors, administrators). Accessible at `/api/v1/users/{userId}`, users:
- Own submitted questions and quiz attempts
- Have role-based permissions (student, instructor, admin)
- Are enrolled in specific courses
- Track learning progress and interaction history

User authentication follows stateless JWT token patterns for scalability.

### Resource Relationships
![Learnia API Resource Relationships](https://github.com/AmirhosseinAyoubi/Learnia/blob/main/API_diagram.png)
*Figure 1: Learnia API Resource Relationships*

**Relationship Details:**

- A **Course** (1) contains many **Documents** (N) and tracks all **Questions** (N) within its scope
- Each **Document** (1) is automatically chunked into multiple **ContentChunks** (N) during processing
- **ContentChunks** serve as the knowledge base for **Quiz** generation and **Question** answer retrieval
- **Users** (1) create **Questions** (N) and attempt **Quizzes** (N) with recorded results
- **Questions** reference specific **Courses** or **Documents** to provide contextual AI responses
- **Quizzes** are generated from one or more **ContentChunks** based on selected topics

---

## API consumers
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least one client and one service that could use your Web API. You must explain here what is the functionality provided by the client/service, and how it uses the Web API to implement this functionality. 
</bloquote>

</details>

---

:pencil2: *Write your text here*

**Human-Usable Client: Student Web Application**

The Learnia Student Web Application is a browser-based single-page application (SPA) that uses the Learnia API to provide an interactive learning dashboard for students.
How it interacts with the API:
1. Course Management:
* Fetches enrolled courses: GET /api/v1/courses?userId={userId}
* Retrieves course details: GET /api/v1/courses/{courseId}
* Displays course overview with the number of documents and recent activity
2. Document Viewing:
* Lists course documents: GET /api/v1/documents?courseId={courseId}
* Retrieves document content: GET /api/v1/documents/{docId}
* Renders slides/pages with in-browser PDF viewer or slide carousel
* Shows processing status for newly uploaded materials
3. Interactive Q&A:
* Student types question in chat-style interface
* Posts a question with context: POST /api/v1/questions with body:

{

  "courseId": "123",

  "documentId": "456",

  "questionText": "What is database normalization?"

}
* Receives AI-generated explanation with references to specific slides
* Displays the answer together with relevant content chunks
* Allows upvoting helpful answers: PUT /api/v1/questions/{qId}/upvote
4. Quiz Practice:
* Requests quiz generation: POST /api/v1/quizzes with parameters (document, topic, difficulty, question count)
* Fetches generated quiz: GET /api/v1/quizzes/{quizId}
* Presents interactive multiple-choice interface with timed responses
* Submits answers: POST /api/v1/quizzes/{quizId}/attempts
* Displays results with explanations for incorrect answers
5. Content Search:
* Performs semantic search: GET /api/v1/chunks?search={query}&courseId={id}
* Displays ranked results across all enrolled course materials
* Highlights matching content with source document links

User Value: Students can upload lecture slides at the start of each week, immediately ask questions about confusing concepts covered in class, generate unlimited practice quizzes tailored to upcoming exams, and search across all their course materials from a single interface without switching between multiple applications.

**Machine-to-Machine Service: LMS Integration Connector**

The Learnia LMS Connector is an automated backend service that connects the Learnia API with existing Learning Management Systems (Moodle, Canvas, Blackboard, or custom institutional platforms).

How it interacts with the API:
1. Automated Document Synchronization:
- Monitors LMS course folders using LMS-specific webhooks or scheduled polling
- When instructors upload new materials to LMS:
   * Downloads document from LMS storage
   * Authenticates to Learnia: POST /api/v1/auth/token with service credentials
   * Creates course if not exists: POST /api/v1/courses
   * Uploads document: POST /api/v1/documents with multipart/form-data
   * Polls processing status: GET /api/v1/documents/{docId}/status
- No manual intervention required by instructors
2. Batch Quiz Generation for Assessments:
- Scheduled job runs weekly before exam periods
- For each course module:
   * Retrieves relevant documents: GET /api/v1/documents?courseId={id}&module={name}
   * Generates quiz bank: POST /api/v1/quizzes/batch with parameters:

   {

  "documentIds": ["123", "456"],

  "questionsPerTopic": 10,

  "difficultyLevels": ["easy", "medium", "hard"]

   }
   
   * Exports quiz data to LMS-compatible format (QTI, GIFT, CSV)
   * Imports quiz bank into LMS quiz tool via LMS API
3. Student Engagement Analytics:
- Aggregates question data: GET /api/v1/questions?courseId={id}&dateFrom={date}
- Analyzes which topics generate most questions (indicating confusion)
- Retrieves quiz performance metrics: GET /api/v1/quizzes/analytics?courseId={id}
- Generates instructor dashboard reports showing:
   * Most frequently asked topics
   * Average quiz scores per content chunk
   * Student engagement trends over time
- Pushes analytics to LMS instructor dashboard
4. Intelligent Content Linking:
- When students view a lecture in LMS:
  * Fetches related chunks: GET /api/v1/chunks?relatedTo={chunkId}
  * Queries similar questions: GET /api/v1/questions?similar={text}
- Automatically creates "Related Materials" and "Common Questions" sections in LMS
- Provides cross-course recommendations based on content similarity

System Value: This connector eliminates manual data entry for instructors, enables seamless integration with existing educational infrastructure that institutions have already invested in, and provides cross-platform AI intelligence that enhances traditional LMS capabilities without requiring students to learn a completely new system.

**Additional Client Example: Mobile Study Companion**

A mobile application (iOS/Android) could consume the same API endpoints to provide on-the-go learning:

* Voice-based question asking using POST /api/v1/questions
* Push notifications for new course materials via webhook subscriptions
* Offline quiz practice with synced attempts when connectivity returns
* Quick document search during commutes or between classes

## Related work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Provide a link to the API documentation. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection with examples from the API. 

Finally, provide at least one example client that uses this API explaining a bit what it is doing and how it is using the API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---



:pencil2: *Write your text here*

**API Classification and Offerings**

The Learnia API is classified as an AI-powered educational content processing and delivery API within the educational technology (EdTech) domain. It combines document management services, natural language processing capabilities, and generative AI inference to provide intelligent learning experiences. The API belongs to the same ecosystem as platforms like Quizlet API, Knowt, and QuizAPI.

What Learnia API offers to client applications:

1. **Document Intelligence Services**
Clients upload unstructured course materials (PDFs, PowerPoint files) and receive structured, machine-readable content with automatically extracted topics, key concepts, and semantic embeddings. This eliminates the need for clients to implement their own document parsing and NLP pipelines.

2. **Context-Aware Question Answering**
Unlike simple keyword search APIs, Learnia provides intelligent Q&A by analyzing uploaded documents, retrieving relevant content chunks using semantic similarity, and generating natural language explanations tailored to student questions. Responses include citations to specific slides or document sections.

3. **Automated Assessment Generation**
The API generates quiz questions, multiple-choice options, correct answers, and detailed explanations from course content. This reduces manual assessment creation effort for instructors and provides unlimited practice opportunities for students. Questions can be filtered by difficulty level and topic.

4. **Semantic Search and Content Discovery**
Clients can search across course materials using natural language queries rather than exact keyword matching. The API returns ranked results based on semantic similarity using vector embeddings, enabling students to discover related concepts across different lectures and courses.

5. **RESTful Standard Interface**
All services follow REST architectural principles with predictable resource-based URLs, standard HTTP methods (GET, POST, PUT, DELETE), proper status codes (200, 201, 400, 401, 404, 500), and JSON request/response formats. This standardization makes integration straightforward for any client platform (web, mobile, desktop).

6. **Versioned and Documented API**
The API uses URL-based versioning (/api/v1/, /api/v2/) to prevent breaking changes in production systems. Comprehensive OpenAPI (Swagger) documentation provides interactive testing interfaces, request/response examples, and authentication details.

**Example Client: Using QuizAPI**

QuizAPI is an existing SaaS platform that provides technical quiz questions across various topics (Linux, DevOps, programming languages).

API documentation link: https://quizapi.io/docs

If a similar educational platform were to integrate with Learnia API, the interaction would work as follows:

How a quiz platform uses Learnia API:

1. Content Ingestion:
   * Instructors or content creators upload course materials through the platform's interface
   * Platform sends documents to Learnia: POST /api/v1/documents
   * Polls for processing completion: GET /api/v1/documents/{docId}/status
   * Once processed, content becomes available for quiz generation
2. Dynamic Quiz Creation:
   - When a student requests practice questions on a specific topic:
        * Platform calls: POST /api/v1/quizzes with parameters (topic, difficulty, count)
        * Receives generated quiz with questions and options
   - Platform renders questions in its native UI format
   - Students submit answers through platform interface
3. Answer Verification and Explanation:
   * Platform fetches quiz results: GET /api/v1/quizzes/{quizId}
   * Displays correct answers with AI-generated explanations
   * Shows which content chunks were sources for each question
   * Allows students to ask follow-up questions via POST /api/v1/questions
4. Progress Tracking and Analytics:
   * Platform aggregates quiz attempt data: GET /api/v1/quizzes/attempts?userId={id}
   * Identifies weak topics based on performance metrics
   * Generates personalized study recommendations
   * Creates adaptive learning paths by requesting targeted quizzes on weak areas

Value to quiz platform users: By integrating with Learnia API, quiz platforms can offload complex document processing, NLP, and LLM inference to a dedicated microservice. This allows their development teams to focus on user experience, gamification features, and platform-specific functionality rather than maintaining expensive AI infrastructure and model training pipelines.

**Similar Educational APIs**

Other educational platforms that could benefit from Learnia API integration:
- Knowt - AI study tool for flashcard and quiz generation from lecture materials
- Quizlet - Flashcard platform that could enhance automated content creation
- Notion Education - Note-taking platform that could add AI question answering to study notes
- StudyBlue/Chegg - Study resource platforms requiring intelligent content processing
- Custom institutional learning platforms - University-specific portals needing AI capabilities

All these platforms share a common need: transforming static educational content into personalized learning experiences that is exactly what the Learnia API provides through a standardized, scalable REST interface.


# Use of AI

---

We used Claude AI (Anthropic) to:
   - Brainstorming, review, and structure the text in drafts
   - Refine technical descriptions for clarity

---


# Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|||| 
|||| 
|||| 
|||| 
||||