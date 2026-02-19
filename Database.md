# Important information for Deadline 2

:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 2** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section students must design and implement the database structure (mainly the data model).

In this section you must implement:
<ul>
<li>The database table structure.</li>
<li>The data models (ORM)</li>
<li>Data models access methods (if needed)</li>
<li>Populating the database using the models you have created</li>
<ul>
</bloquote>
<strong>In this section you should aim for a high quality small implementation instead of implementing a lot of features containing bugs and lack of proper documentation.</strong>
<h3>SECTION GOALS:</h3>
<ol>
<li>Understand database basics</li>
<li>Understand how to use ORM to create database schema and populate a database</li>
<li>Setup and configure database</li>
<li>Implement database backend</li>
</ol>
</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# Database design and implementation

## Database design
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe your database. The documentation must include:
<ul>
<li>A name and a short description of each database model. Describe in one or two sentences what the model represents.</li>
<li>An enumeration of the attributes (columns) of each model. Each attribute must include:
	<ul>
		<li>Its type and restrictions (values that can take)</li>
		<li>A short description of the attribute whenever the name is not explicit enough. E.g. If you are describing the users of a "forum", it is not necessary to explain the attributes "name", "surname" or "address" </li>because their meanings are obvious.
		<li>Characteristics of this attribute (e.g. if it is unique, if it contains default values)</li>
	</ul>
</li>
<li>Connection with other models (primary keys and foreign keys)</li>
<li>Other keys</li>
</ul>
You can use the table skeleton provided below

For this section you can use a visual tool to generate a diagram. Be sure that the digram contains all the information provided in the models. Some tools you can use include: <a href="https://www.dbdesigner.net/">https://dbdesigner.net/</a>, <a href="https://www.lucidchart.com/pages/tour/ER_diagram_tool">https://www.lucidchart.com/pages/tour/ER_diagram_tool</a>, <a href="https://dbdiffo.com/">https://dbdiffo.com/</a>

</bloquote>

</details>
# Database design and implementation

:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 2** *(see course information at Lovelace)* [web:78]

---

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section students must design and implement the database structure (mainly the data model).

In this section you must implement:
<ul>
<li>The database table structure.</li>
<li>The data models (ORM)</li>
<li>Data models access methods (if needed)</li>
<li>Populating the database using the models you have created</li>
<ul>
</bloquote>

<strong>In this section you should aim for a high quality small implementation instead of implementing a lot of features containing bugs and lack of proper documentation.</strong>

<h3>SECTION GOALS:</h3>
<ol>
<li>Understand database basics</li>
<li>Understand how to use ORM to create database schema and populate a database</li>
<li>Setup and configure database</li>
<li>Implement database backend</li>
</ol>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

## Database design

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content included in this section</strong>
</summary>

<bloquote>
This section describes the database design using a database-per-service pattern. It includes:
<ul>
<li>A name and short description of each database model (table).</li>
<li>An enumeration of the attributes (columns) of each model, including types, restrictions, and characteristics.</li>
<li>Connections with other models (primary keys and foreign keys).</li>
<li>Other keys (unique constraints, indexes).</li>
<li>Diagram placeholders for service-level ER diagrams.</li>
</ul>
</bloquote>

</details>

---

### Database overview

The platform uses a <strong>database-per-service</strong> pattern with 7 separate PostgreSQL databases:

1. <code>learnia_auth_db</code> - Authentication & Authorization  
2. <code>learnia_user_db</code> - User Management & Activity Tracking  
3. <code>learnia_course_db</code> - Courses, Modules, Lessons, Enrollments, Workspaces  
4. <code>learnia_document_db</code> - Document Metadata & File Storage  
5. <code>learnia_content_db</code> - Content Chunks & Embeddings (with pgvector)  
6. <code>learnia_question_db</code> - Questions & Answers  
7. <code>learnia_quiz_db</code> - Quizzes, Questions & Attempts  

---

## Auth Service (<code>learnia_auth_db</code>)
![Auth Service ER Diagram](https://raw.githubusercontent.com/AmirhosseinAyoubi/Learnia/main/database_diagrams/refresh_and_blacklisted_tokens.jpeg)

<p><strong>Purpose:</strong> JWT refresh token rotation and token revocation tracking.</p>



---

<details>
<summary>
<strong>Model: refresh_tokens</strong>
</summary>

<bloquote>
<strong>Description:</strong> Stores refresh tokens for JWT rotation (multiple sessions per user).
</bloquote>

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|UUID|PRIMARY KEY|Unique identifier for a refresh token record|Default: gen_random_uuid()|PK|
|user_id|UUID|NOT NULL|User identifier (owned by User Service)|- |Soft reference to <code>learnia_user_db.users.id</code>|
|token|TEXT|NOT NULL, UNIQUE|Refresh token string|-|Unique key|
|expires_at|TIMESTAMP|NOT NULL|Token expiration timestamp|-| - |
|created_at|TIMESTAMP|NOT NULL|Token creation timestamp|Default: CURRENT_TIMESTAMP| - |
|revoked_at|TIMESTAMP|NULL|Revocation timestamp; NULL if active|Default: NULL| - |

<bloquote>
<strong>Indexes:</strong>
<ul>
<li><code>idx_refresh_tokens_user_id_expires</code> (user_id, expires_at)</li>
<li><code>idx_refresh_tokens_token</code> (token)</li>
<li><code>idx_refresh_tokens_expires_at</code> (expires_at)</li>
</ul>
</bloquote>

</details>

---

<details>
<summary>
<strong>Model: blacklisted_tokens</strong>
</summary>

<bloquote>
<strong>Description:</strong> Stores revoked JWT token hashes that must be rejected until expiration.
</bloquote>

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|UUID|PRIMARY KEY|Unique identifier for a blacklist record|Default: gen_random_uuid()|PK|
|token_hash|TEXT|NOT NULL, UNIQUE|Hashed JWT token|-|Unique key|
|expires_at|TIMESTAMP|NOT NULL|Token expiration timestamp|-| - |
|blacklisted_at|TIMESTAMP|NOT NULL|Blacklist timestamp|Default: CURRENT_TIMESTAMP| - |

<bloquote>
<strong>Indexes:</strong>
<ul>
<li><code>idx_blacklisted_tokens_token_hash</code> (token_hash)</li>
<li><code>idx_blacklisted_tokens_expires_at</code> (expires_at)</li>
</ul>
</bloquote>

</details>

---

## User Service (<code>learnia_user_db</code>)
![User Service ER Diagram](https://raw.githubusercontent.com/AmirhosseinAyoubi/Learnia/main/database_diagrams/users.jpeg)
<p><strong>Purpose:</strong> Stores user profiles/credentials and activity tracking for analytics.</p>



---

<details>
<summary>
<strong>Model: users</strong>
</summary>

<bloquote>
<strong>Description:</strong> Core user account data (identity, credentials, role, and status flags).
</bloquote>

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|UUID|PRIMARY KEY|Unique user identifier|Default: gen_random_uuid()|PK|
|email|VARCHAR(255)|NOT NULL, UNIQUE|User email address|-|Unique key|
|username|VARCHAR(100)|NOT NULL, UNIQUE|User’s public username|-|Unique key|
|password_hash|VARCHAR(255)|NOT NULL|Hashed password (never store plaintext)|- | - |
|first_name|VARCHAR(100)|NOT NULL|User’s first name|-| - |
|last_name|VARCHAR(100)|NOT NULL|User’s last name|-| - |
|role|user_role|NOT NULL|Authorization role|Default: STUDENT|Enum: STUDENT/INSTRUCTOR/ADMIN|
|avatar_url|TEXT|NULL|Avatar image URL|Default: NULL| - |
|is_active|BOOLEAN|NOT NULL|Account enabled/disabled|Default: true| - |
|is_verified|BOOLEAN|NOT NULL|Email verified flag|Default: false| - |
|created_at|TIMESTAMP|NOT NULL|Creation timestamp|Default: CURRENT_TIMESTAMP| - |
|updated_at|TIMESTAMP|NOT NULL|Last update timestamp|Default: CURRENT_TIMESTAMP| - |

<bloquote>
<strong>Enum Types:</strong>
<ul>
<li><code>user_role</code>: STUDENT, INSTRUCTOR, ADMIN</li>
</ul>
</bloquote>

<bloquote>
<strong>Indexes:</strong>
<ul>
<li><code>idx_users_email</code> (email)</li>
<li><code>idx_users_username</code> (username)</li>
<li><code>idx_users_role</code> (role)</li>
<li><code>idx_users_is_active</code> (is_active)</li>
<li><code>idx_users_created_at</code> (created_at)</li>
</ul>
</bloquote>

</details>

---

<details>
<summary>
<strong>Model: user_activities</strong>
</summary>

<bloquote>
<strong>Description:</strong> Tracks user activity events for analytics dashboards (e.g., quiz attempts, document views).
</bloquote>

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|UUID|PRIMARY KEY|Unique activity identifier|Default: gen_random_uuid()|PK|
|user_id|UUID|NOT NULL|User who performed the activity|-|FK → <code>users.id</code> ON DELETE CASCADE|
|activity_type|VARCHAR(50)|NOT NULL|Event type (DOCUMENT_VIEW, QUIZ_ATTEMPT, etc.)|-| - |
|entity_type|VARCHAR(50)|NOT NULL|Target entity type (DOCUMENT, QUIZ, QUESTION, etc.)|-| - |
|entity_id|UUID|NULL|Target entity UUID (optional)|Default: NULL|Soft reference to other services by UUID|
|metadata|JSONB|NULL|Flexible context (time spent, score, etc.)|Default: NULL| - |
|created_at|TIMESTAMP|NOT NULL|Activity timestamp|Default: CURRENT_TIMESTAMP| - |

<bloquote>
<strong>Indexes:</strong>
<ul>
<li><code>idx_user_activities_user_id_created_at</code> (user_id, created_at DESC)</li>
<li><code>idx_user_activities_activity_type_created_at</code> (activity_type, created_at DESC)</li>
<li><code>idx_user_activities_entity_type_id</code> (entity_type, entity_id)</li>
<li><code>idx_user_activities_created_at</code> (created_at DESC)</li>
<li><code>idx_user_activities_metadata</code> (GIN index on metadata)</li>
</ul>
</bloquote>

</details>

---

## Course Service (<code>learnia_course_db</code>)
![Course Service ER Diagram](https://raw.githubusercontent.com/AmirhosseinAyoubi/Learnia/main/database_diagrams/courses.jpeg)

<p><strong>Purpose:</strong> Stores courses and their hierarchy (modules/lessons), enrollments, and student workspaces.</p>



---

<details>
<summary>
<strong>Model: courses</strong>
</summary>

<bloquote>
<strong>Description:</strong> Instructor-created course definition and publication state.
</bloquote>

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|UUID|PRIMARY KEY|Course identifier|Default: gen_random_uuid()|PK|
|title|VARCHAR(255)|NOT NULL|Course title|-| - |
|description|TEXT|NULL|Course description|Default: NULL| - |
|instructor_id|UUID|NOT NULL|Instructor user UUID|-|Soft reference to <code>learnia_user_db.users.id</code>|
|category|VARCHAR(100)|NULL|Course category|Default: NULL| - |
|thumbnail_url|TEXT|NULL|Thumbnail image URL|Default: NULL| - |
|is_published|BOOLEAN|NOT NULL|Publication status|Default: false| - |
|created_at|TIMESTAMP|NOT NULL|Creation timestamp|Default: CURRENT_TIMESTAMP| - |
|updated_at|TIMESTAMP|NOT NULL|Last update timestamp|Default: CURRENT_TIMESTAMP| - |

<bloquote>
<strong>Indexes:</strong>
<ul>
<li><code>idx_courses_instructor_id</code> (instructor_id)</li>
<li><code>idx_courses_is_published_created_at</code> (is_published, created_at DESC)</li>
<li><code>idx_courses_category</code> (category)</li>
</ul>
</bloquote>

</details>

---

<details>
<summary>
<strong>Model: modules</strong>
</summary>

<bloquote>
<strong>Description:</strong> A course module used to group lessons; ordered within a course.
</bloquote>

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|UUID|PRIMARY KEY|Module identifier|Default: gen_random_uuid()|PK|
|course_id|UUID|NOT NULL|Parent course id|-|FK → courses(id) ON DELETE CASCADE|
|title|VARCHAR(255)|NOT NULL|Module title|-| - |
|description|TEXT|NULL|Module description|Default: NULL| - |
|order_index|INTEGER|NOT NULL|Display order in course|-| - |
|created_at|TIMESTAMP|NOT NULL|Creation timestamp|Default: CURRENT_TIMESTAMP| - |
|updated_at|TIMESTAMP|NOT NULL|Last update timestamp|Default: CURRENT_TIMESTAMP| - |

<blockquote>
<strong>Indexes:</strong>
<ul>
<li><code>idx_modules_course_id_order</code> (course_id, order_index)</li>
<li><code>idx_modules_course_id</code> (course_id)</li>
</ul>
</blockquote>

<blockquote>
<strong>Unique Constraints:</strong>
<ul>
<li><code>unique_modules_course_id_order_index</code> (course_id, order_index)</li>
</ul>
</blockquote>
</details>

---

<details>
<summary>
<strong>Model: lessons</strong>
</summary>

<bloquote>
<strong>Description:</strong> A lesson inside a module; ordered within a module.
</bloquote>

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|UUID|PRIMARY KEY|Lesson identifier|Default: gen_random_uuid()|PK|
|module_id|UUID|NOT NULL|Parent module id|-|FK → modules(id) ON DELETE CASCADE|
|title|VARCHAR(255)|NOT NULL|Lesson title|-| - |
|description|TEXT|NULL|Lesson description|Default: NULL| - |
|order_index|INTEGER|NOT NULL|Display order in module|-| - |
|created_at|TIMESTAMP|NOT NULL|Creation timestamp|Default: CURRENT_TIMESTAMP| - |
|updated_at|TIMESTAMP|NOT NULL|Last update timestamp|Default: CURRENT_TIMESTAMP| - |

<bloquote>
<strong>Indexes:</strong>
<ul>
<li><code>idx_lessons_module_id_order</code> (module_id, order_index)</li>
<li><code>idx_lessons_module_id</code> (module_id)</li>
</ul>
</bloquote>

<blockquote>
<strong>Unique Constraints:</strong>
<ul>
<li><code>unique_lessons_module_id_order_index</code> (module_id, order_index)</li>
</ul>
</blockquote>
</details>

---

<details>
<summary>
<strong>Model: course_enrollments</strong>
</summary>

<bloquote>
<strong>Description:</strong> Enrollment records linking students to instructor-created courses (prevents duplicates).
</bloquote>

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|UUID|PRIMARY KEY|Enrollment identifier|Default: gen_random_uuid()|PK|
|course_id|UUID|NOT NULL|Course id|-|FK → courses(id) ON DELETE CASCADE|
|student_id|UUID|NOT NULL|Student user UUID|-|Soft reference to <code>learnia_user_db.users.id</code>|
|enrolled_at|TIMESTAMP|NOT NULL|Enrollment timestamp|Default: CURRENT_TIMESTAMP| - |
|status|enrollment_status|NOT NULL|Enrollment status|Default: ACTIVE|Enum: ACTIVE/COMPLETED/DROPPED|
|unique_enrollment|(constraint)|UNIQUE(course_id, student_id)|Prevents double enrollment|-|Other key|

<bloquote>
<strong>Indexes:</strong>
<ul>
<li><code>idx_enrollments_course_id_status</code> (course_id, status)</li>
<li><code>idx_enrollments_student_id_status</code> (student_id, status)</li>
<li><code>idx_enrollments_student_id</code> (student_id)</li>
<li><code>idx_enrollments_enrolled_at</code> (enrolled_at DESC)</li>
</ul>
</bloquote>

</details>

---

<details>
<summary>
<strong>Model: student_workspaces</strong>
</summary>

<bloquote>
<strong>Description:</strong> Student-owned workspaces used to organize learning materials; optionally linked to an instructor course.
</bloquote>

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|UUID|PRIMARY KEY|Workspace identifier|Default: gen_random_uuid()|PK|
|student_id|UUID|NOT NULL|Workspace owner (student)|-|Soft reference to <code>learnia_user_db.users.id</code>|
|course_id|UUID|NULL|Optional link to instructor course|Default: NULL|FK → courses(id) ON DELETE SET NULL|
|title|VARCHAR(255)|NOT NULL|Student-defined workspace name|-| - |
|description|TEXT|NULL|Workspace description|Default: NULL| - |
|created_at|TIMESTAMP|NOT NULL|Creation timestamp|Default: CURRENT_TIMESTAMP| - |
|updated_at|TIMESTAMP|NOT NULL|Last update timestamp|Default: CURRENT_TIMESTAMP| - |

<bloquote>
<strong>Indexes:</strong>
<ul>
<li><code>idx_workspaces_student_id_created_at</code> (student_id, created_at DESC)</li>
<li><code>idx_workspaces_course_id</code> (course_id)</li>
<li><code>idx_workspaces_student_id</code> (student_id)</li>
</ul>
</bloquote>

</details>

---

<details>
<summary>
<strong>Model: workspace_documents</strong>
</summary>

<bloquote>
<strong>Description:</strong> Join table supporting many-to-many relation between workspaces and documents.
</bloquote>

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|UUID|PRIMARY KEY|Join row identifier|Default: gen_random_uuid()|PK|
|workspace_id|UUID|NOT NULL|Workspace id|-|FK → student_workspaces(id) ON DELETE CASCADE|
|document_id|UUID|NOT NULL|Document UUID (owned by Document Service)|-|Soft reference to <code>learnia_document_db.documents.id</code>|
|added_at|TIMESTAMP|NOT NULL|Time document was added|Default: CURRENT_TIMESTAMP| - |
|unique_workspace_document|(constraint)|UNIQUE(workspace_id, document_id)|Prevents duplicates|-|Other key|

<bloquote>
<strong>Indexes:</strong>
<ul>
<li><code>idx_workspace_documents_workspace_id</code> (workspace_id)</li>
<li><code>idx_workspace_documents_document_id</code> (document_id)</li>
<li><code>idx_workspace_documents_added_at</code> (added_at DESC)</li>
</ul>
</bloquote>

</details>

---

## Document Service (<code>learnia_document_db</code>)
![Document Service ER Diagram](https://raw.githubusercontent.com/AmirhosseinAyoubi/Learnia/main/database_diagrams/documents.jpeg)
<p><strong>Purpose:</strong> Stores document metadata, storage references, and processing job status.</p>


---

<details>
<summary>
<strong>Model: documents</strong>
</summary>

<bloquote>
<strong>Description:</strong> Metadata for uploaded documents and their processing state (PENDING → PROCESSING → COMPLETED/FAILED).
</bloquote>

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|UUID|PRIMARY KEY|Document identifier|Default: gen_random_uuid()|PK|
|title|VARCHAR(255)|NOT NULL|Document title|-| - |
|file_name|VARCHAR(255)|NOT NULL|Original filename|-| - |
|file_type|VARCHAR(50)|NOT NULL|Document type (PDF/PPTX/TXT/etc.)|-| - |
|file_size|BIGINT|NOT NULL|File size in bytes|-| - |
|file_url|TEXT|NOT NULL|Storage location (S3 path/local path)|-| - |
|uploaded_by|UUID|NOT NULL|Uploader user UUID|-|Soft reference to <code>learnia_user_db.users.id</code>|
|workspace_id|UUID|NULL|Workspace UUID (if uploaded into workspace)|Default: NULL|Soft reference to <code>learnia_course_db.student_workspaces.id</code>|
|processing_status|processing_status|NOT NULL|Processing state|Default: PENDING|Enum: PENDING/PROCESSING/COMPLETED/FAILED|
|processing_error|TEXT|NULL|Error message if failed|Default: NULL| - |
|page_count|INTEGER|NULL|Pages/slides count|Default: NULL| - |
|created_at|TIMESTAMP|NOT NULL|Creation timestamp|Default: CURRENT_TIMESTAMP| - |
|updated_at|TIMESTAMP|NOT NULL|Last update timestamp|Default: CURRENT_TIMESTAMP| - |

<bloquote>
<strong>Indexes:</strong>
<ul>
<li><code>idx_documents_uploaded_by_created_at</code> (uploaded_by, created_at DESC)</li>
<li><code>idx_documents_workspace_id</code> (workspace_id)</li>
<li><code>idx_documents_processing_status</code> (processing_status)</li>
<li><code>idx_documents_file_type</code> (file_type)</li>
<li><code>idx_documents_created_at</code> (created_at DESC)</li>
</ul>
</bloquote>

</details>

---

<details>
<summary>
<strong>Model: document_processing_jobs</strong>
</summary>

<bloquote>
<strong>Description:</strong> Tracks processing jobs for each document (start/completion/errors) to support monitoring and retries.
</bloquote>

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|UUID|PRIMARY KEY|Processing job identifier|Default: gen_random_uuid()|PK|
|document_id|UUID|NOT NULL|Document being processed|-|FK → documents(id) ON DELETE CASCADE|
|status|VARCHAR(50)|NOT NULL|Job status string|-| - |
|started_at|TIMESTAMP|NOT NULL|Job start time|Default: CURRENT_TIMESTAMP| - |
|completed_at|TIMESTAMP|NULL|Job completion time|Default: NULL| - |
|error_message|TEXT|NULL|Error details if failed|Default: NULL| - |

<bloquote>
<strong>Indexes:</strong>
<ul>
<li><code>idx_processing_jobs_document_id_status</code> (document_id, status)</li>
<li><code>idx_processing_jobs_status</code> (status)</li>
<li><code>idx_processing_jobs_started_at</code> (started_at DESC)</li>
</ul>
</bloquote>

</details>

---

## Content Service (<code>learnia_content_db</code>)
![Content Service ER Diagram](https://raw.githubusercontent.com/AmirhosseinAyoubi/Learnia/main/database_diagrams/content_chunks.jpeg)
<p><strong>Purpose:</strong> Stores extracted text chunks and vector embeddings for semantic search (<code>pgvector</code>).</p>



---

<details>
<summary>
<strong>Model: content_chunks</strong>
</summary>

<bloquote>
<strong>Description:</strong> Text chunks extracted from documents (used for embedding generation and retrieval).
</bloquote>

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|UUID|PRIMARY KEY|Chunk identifier|Default: gen_random_uuid()|PK|
|document_id|UUID|NOT NULL|Document UUID that produced this chunk|-|Soft reference to <code>learnia_document_db.documents.id</code>|
|chunk_index|INTEGER|NOT NULL|Order of chunk within document|-| - |
|content|TEXT|NOT NULL|Extracted text content|-| - |
|page_number|INTEGER|NULL|Page/slide number|Default: NULL| - |
|metadata|JSONB|NULL|Additional context (section/slide/etc.)|Default: NULL| - |
|created_at|TIMESTAMP|NOT NULL|Creation timestamp|Default: CURRENT_TIMESTAMP| - |

<bloquote>
<strong>Indexes:</strong>
<ul>
<li><code>idx_content_chunks_document_id_index</code> (document_id, chunk_index)</li>
<li><code>idx_content_chunks_document_id</code> (document_id)</li>
<li><code>idx_content_chunks_page_number</code> (page_number)</li>
<li><code>idx_content_chunks_metadata</code> (GIN index on metadata)</li>
</ul>
</bloquote>

<blockquote>
<strong>Unique Constraints:</strong>
<ul>
<li><code>unique_content_chunks_document_id_chunk_index</code> (document_id, chunk_index)</li>
</ul>
</blockquote>
</details>

---

<details>
<summary>
<strong>Model: embeddings</strong>
</summary>

<bloquote>
<strong>Description:</strong> Stores embedding vectors (one per chunk) for semantic similarity search using pgvector.
</bloquote>

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|UUID|PRIMARY KEY|Embedding identifier|Default: gen_random_uuid()|PK|
|chunk_id|UUID|NOT NULL, UNIQUE|Chunk UUID for this embedding|-|FK → content_chunks(id) ON DELETE CASCADE|
|embedding|vector(1536)|NOT NULL|Embedding vector (1536 dims)|-| - |
|model|VARCHAR(50)|NOT NULL|Embedding model used|Default: text-embedding-ada-002| - |
|created_at|TIMESTAMP|NOT NULL|Creation timestamp|Default: CURRENT_TIMESTAMP| - |

<bloquote>
<strong>Indexes:</strong>
<ul>
<li><code>idx_embeddings_vector</code> (IVFFlat on embedding for cosine similarity)</li>
<li><code>idx_embeddings_chunk_id</code> (chunk_id)</li>
<li><code>idx_embeddings_model</code> (model)</li>
</ul>
</bloquote>

</details>

---

## Question Service (<code>learnia_question_db</code>)
![Question Service ER Diagram](https://raw.githubusercontent.com/AmirhosseinAyoubi/Learnia/main/database_diagrams/questions_and_answers.jpeg)
<p><strong>Purpose:</strong> Stores student questions and answers (AI-generated or manual), including source references.</p>



---

<details>
<summary>
<strong>Model: questions</strong>
</summary>

<bloquote>
<strong>Description:</strong> A question asked by a user within a workspace context (optionally linked to a document).
</bloquote>

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|UUID|PRIMARY KEY|Question identifier|Default: gen_random_uuid()|PK|
|user_id|UUID|NOT NULL|Asking user UUID|-|Soft reference to <code>learnia_user_db.users.id</code>|
|workspace_id|UUID|NOT NULL|Workspace context UUID|-|Soft reference to <code>learnia_course_db.student_workspaces.id</code>|
|document_id|UUID|NULL|Optional document context|Default: NULL|Soft reference to <code>learnia_document_db.documents.id</code>|
|title|VARCHAR(255)|NOT NULL|Question title|-| - |
|content|TEXT|NOT NULL|Question body|-| - |
|is_resolved|BOOLEAN|NOT NULL|Resolved flag|Default: false| - |
|created_at|TIMESTAMP|NOT NULL|Creation timestamp|Default: CURRENT_TIMESTAMP| - |
|updated_at|TIMESTAMP|NOT NULL|Last update timestamp|Default: CURRENT_TIMESTAMP| - |

<bloquote>
<strong>Indexes:</strong>
<ul>
<li><code>idx_questions_user_id_created_at</code> (user_id, created_at DESC)</li>
<li><code>idx_questions_workspace_id_created_at</code> (workspace_id, created_at DESC)</li>
<li><code>idx_questions_document_id</code> (document_id)</li>
<li><code>idx_questions_is_resolved</code> (is_resolved)</li>
<li><code>idx_questions_created_at</code> (created_at DESC)</li>
</ul>
</bloquote>

</details>

---

<details>
<summary>
<strong>Model: answers</strong>
</summary>

<bloquote>
<strong>Description:</strong> Answers to questions; may be AI-generated and include chunk references used to produce the answer.
</bloquote>

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|UUID|PRIMARY KEY|Answer identifier|Default: gen_random_uuid()|PK|
|question_id|UUID|NOT NULL|Parent question UUID|-|FK → questions(id) ON DELETE CASCADE|
|content|TEXT|NOT NULL|Answer text|-| - |
|is_ai_generated|BOOLEAN|NOT NULL|True if AI-generated|Default: false| - |
|source_chunks|JSONB|NULL|Chunk IDs used (traceability)|Default: NULL|Soft references to <code>learnia_content_db.content_chunks.id</code>|
|created_at|TIMESTAMP|NOT NULL|Creation timestamp|Default: CURRENT_TIMESTAMP| - |
|updated_at|TIMESTAMP|NOT NULL|Last update timestamp|Default: CURRENT_TIMESTAMP| - |

<bloquote>
<strong>Indexes:</strong>
<ul>
<li><code>idx_answers_question_id_created_at</code> (question_id, created_at DESC)</li>
<li><code>idx_answers_is_ai_generated</code> (is_ai_generated)</li>
<li><code>idx_answers_source_chunks</code> (GIN index on source_chunks)</li>
</ul>
</bloquote>

</details>

---

## Quiz Service (<code>learnia_quiz_db</code>)
![Quiz Service ER Diagram](https://raw.githubusercontent.com/AmirhosseinAyoubi/Learnia/main/database_diagrams/quizzes.jpeg)
<p><strong>Purpose:</strong> Stores quizzes, quiz questions, attempts, and attempt answers including scoring.</p>


---

<details>
<summary>
<strong>Model: quizzes</strong>
</summary>

<bloquote>
<strong>Description:</strong> Quiz definition scoped to a workspace and optionally tied to a document.
</bloquote>

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|UUID|PRIMARY KEY|Quiz identifier|Default: gen_random_uuid()|PK|
|workspace_id|UUID|NOT NULL|Workspace context UUID|-|Soft reference to <code>learnia_course_db.student_workspaces.id</code>|
|document_id|UUID|NULL|Optional document context UUID|Default: NULL|Soft reference to <code>learnia_document_db.documents.id</code>|
|title|VARCHAR(255)|NOT NULL|Quiz title|-| - |
|description|TEXT|NULL|Quiz description|Default: NULL| - |
|is_ai_generated|BOOLEAN|NOT NULL|True if AI-generated|Default: false| - |
|created_at|TIMESTAMP|NOT NULL|Creation timestamp|Default: CURRENT_TIMESTAMP| - |
|updated_at|TIMESTAMP|NOT NULL|Last update timestamp|Default: CURRENT_TIMESTAMP| - |

<bloquote>
<strong>Indexes:</strong>
<ul>
<li><code>idx_quizzes_workspace_id_created_at</code> (workspace_id, created_at DESC)</li>
<li><code>idx_quizzes_document_id</code> (document_id)</li>
<li><code>idx_quizzes_is_ai_generated</code> (is_ai_generated)</li>
</ul>
</bloquote>

</details>

---

<details>
<summary>
<strong>Model: quiz_questions</strong>
</summary>

<bloquote>
<strong>Description:</strong> Questions inside a quiz; supports multiple formats via enum and JSON options.
</bloquote>

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|UUID|PRIMARY KEY|Quiz question identifier|Default: gen_random_uuid()|PK|
|quiz_id|UUID|NOT NULL|Parent quiz UUID|-|FK → quizzes(id) ON DELETE CASCADE|
|question_text|TEXT|NOT NULL|Question text|-| - |
|question_type|question_type|NOT NULL|Question type| - |Enum: MULTIPLE_CHOICE/TRUE_FALSE/SHORT_ANSWER|
|options|JSONB|NULL|Answer options (for MC/TF)|Default: NULL|GIN-indexed (other key)|
|correct_answer|TEXT|NOT NULL|Correct answer key|-| - |
|points|INTEGER|NOT NULL|Points for question|Default: 1| - |
|order_index|INTEGER|NOT NULL|Display order within quiz|-| - |
|created_at|TIMESTAMP|NOT NULL|Creation timestamp|Default: CURRENT_TIMESTAMP| - |

<bloquote>
<strong>Enum Types:</strong>
<ul>
<li><code>question_type</code>: MULTIPLE_CHOICE, TRUE_FALSE, SHORT_ANSWER</li>
</ul>
</bloquote>

<bloquote>
<strong>Indexes:</strong>
<ul>
<li><code>idx_quiz_questions_quiz_id_order</code> (quiz_id, order_index)</li>
<li><code>idx_quiz_questions_quiz_id</code> (quiz_id)</li>
<li><code>idx_quiz_questions_question_type</code> (question_type)</li>
<li><code>idx_quiz_questions_options</code> (GIN index on options)</li>
</ul>
</bloquote>

</details>

---

<details>
<summary>
<strong>Model: quiz_attempts</strong>
</summary>

<bloquote>
<strong>Description:</strong> A student’s attempt for a quiz, storing scoring summary and timing.
</bloquote>

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|UUID|PRIMARY KEY|Attempt identifier|Default: gen_random_uuid()|PK|
|quiz_id|UUID|NOT NULL|Parent quiz UUID|-|FK → quizzes(id) ON DELETE CASCADE|
|student_id|UUID|NOT NULL|Attempting student UUID|-|Soft reference to <code>learnia_user_db.users.id</code>|
|score|DECIMAL(5,2)|NOT NULL|Percentage score (0-100)|-| - |
|total_points|INTEGER|NOT NULL|Total points available|-| - |
|earned_points|INTEGER|NOT NULL|Points earned|-| - |
|started_at|TIMESTAMP|NOT NULL|Attempt start|Default: CURRENT_TIMESTAMP| - |
|completed_at|TIMESTAMP|NULL|Attempt completion|Default: NULL| - |

<bloquote>
<strong>Indexes:</strong>
<ul>
<li><code>idx_quiz_attempts_quiz_id_completed_at</code> (quiz_id, completed_at DESC)</li>
<li><code>idx_quiz_attempts_student_id_completed_at</code> (student_id, completed_at DESC)</li>
<li><code>idx_quiz_attempts_student_id</code> (student_id)</li>
<li><code>idx_quiz_attempts_started_at</code> (started_at DESC)</li>
</ul>
</bloquote>

</details>

---

<details>
<summary>
<strong>Model: quiz_attempt_answers</strong>
</summary>

<bloquote>
<strong>Description:</strong> Stores each answer within an attempt (enables review, per-question grading, and analytics).
</bloquote>

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|UUID|PRIMARY KEY|Attempt answer identifier|Default: gen_random_uuid()|PK|
|attempt_id|UUID|NOT NULL|Parent attempt UUID|-|FK → quiz_attempts(id) ON DELETE CASCADE|
|question_id|UUID|NOT NULL|Quiz question UUID|-|FK → quiz_questions(id) ON DELETE CASCADE|
|answer|TEXT|NOT NULL|Student’s answer|-| - |
|is_correct|BOOLEAN|NOT NULL|Correctness flag|-| - |
|points_earned|INTEGER|NOT NULL|Points earned for this answer|-| - |
|answered_at|TIMESTAMP|NOT NULL|Answer timestamp|Default: CURRENT_TIMESTAMP| - |

<bloquote>
<strong>Indexes:</strong>
<ul>
<li><code>idx_attempt_answers_attempt_id</code> (attempt_id)</li>
<li><code>idx_attempt_answers_question_id</code> (question_id)</li>
<li><code>idx_attempt_answers_is_correct</code> (is_correct)</li>
</ul>
</bloquote>

</details>

---

## Summary statistics

|**Item** | **Value**|
|:------: |:--------:|
|Total databases|7|
|Total tables|20|
|Enum types|4 (user_role, enrollment_status, processing_status, question_type)|
|Indexes|60+|
|Cross-service references|Soft references via UUID + API calls|

---

## Database implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository contains: </strong>
<ol>
<li>ORM models and functions (JPA/Hibernate for Spring Boot services; SQLAlchemy for Python services).</li>
<li>SQL scripts/migrations to replicate the schema (Docker init scripts and service migrations).</li>
<li>Populated database (seed scripts or initial data via ORM) for testing.</li>
<li>README instructions for setup, dependencies, and how to populate the database.</li>
</ol>
</bloquote>

</details>

---

## Use of AI

:pencil: If AI tools were used during this deliverable, describe which tools were used and for what purpose.

---

## Resources allocation

|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Database schema design (7 DBs)| | |
|Writing migrations / init SQL| | |
|ORM models (JPA + SQLAlchemy)| | |
|Seed data / population scripts| | |
|ER diagrams + wiki documentation| | |

---

:pencil2: *The table can have the following structure*

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
||||||| 
||||||| 
||||||| 

:pencil2: *Do not forget to include a diagram presenting the relations*

---

## Database implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
<li>The ORM models and functions</li>
<li>A <var>.sql dump</var> (or similar data structure) of a database or the <var>.db file</var> (if you are using SQlite). The provided document must contain enough information to replicate your database. You must provide a populated database in order to test your models.</li>
<li>The scripts used to generate your database (if any)</li>

<li>A README.md file containing:
	<ul>
		<li>All dependencies (external libraries) and how to install them</li>
		<li>Define database (MySQL, SQLite, MariaDB, MongoDB...) and version utilized</li>
		<li>Instructions how to setup the database framework and external libraries you might have used, or a link where it is clearly explained. </li>
		<li>Instructions on how to setup and populate the database.</li>
	</ul>
</li>
<li> If you are using python a `requirements.txt` with the dependencies</li>
</ol>

</bloquote>

</details>

---

:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

# Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

- Brainstorming
- Creation of pseudo-data samples to populate our database
---

# Resources allocation 
| **Student**|**Estimated time**|
|:----------:|:----------------:|
|Amirhossein | 24 hrs           | 
|Ata         | 12 hrs           | 
|Sahar       | 18 hrs           | 