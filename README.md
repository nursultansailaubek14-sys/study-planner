# Study Planner

Web Technologies midterm project: a data-oriented web application (HTML/CSS/JavaScript frontend → Spring Boot REST API → PostgreSQL).

## 1. Topic and purpose

**User:** a student who wants to organise study work.
**Purpose:** record study tasks per subject, change their status (To do / In progress / Done) and see a summary of progress.
**Data:** subjects and study tasks. All sample data is fictional.

## 2. Team and contributions

| Member                 | Role | Practical contribution |
|------------------------| --- | --- |
| _Sailaubek Nursultan_  | Frontend | `static/index.html`, `style.css`, `app.js`: forms, table, filters, error messages |
| _Nurekeyev Bexultan_   | Backend / API | controllers, services, DTOs, validation, `GlobalExceptionHandler` |
| _Khairrulla Yerassyl_  | Database and integration | entities, repositories, PostgreSQL setup, persistence check |
| _Dillabekov Zhanatbek_ | Visualization / testing | `/api/stats`, chart on the page, test requests, documentation |

> Replace the names and describe what each person really did. Everyone must be able to explain the whole request → database flow.

## 3. Prerequisites

- JDK 21
- PostgreSQL 14+ (local install **or** Docker)
- Git

## 4. PostgreSQL setup

**Option A: Docker (optional)**

```bash
cp .env.example .env        # then edit DB_PASSWORD
docker compose up -d        # data is stored in the named volume study_planner_data
```

**Option B: local PostgreSQL**

```sql
CREATE DATABASE study_planner;
```

### Environment variables

| Variable | Meaning | Default |
| --- | --- | --- |
| `DB_URL` | JDBC URL | `jdbc:postgresql://localhost:5432/study_planner` |
| `DB_USERNAME` | database user | `postgres` |
| `DB_PASSWORD` | database password | **no default, must be set** |
| `DB_NAME` | database name (Docker only) | `study_planner` |

Passwords are never stored in the repository (`.env` is git-ignored).

## 5. Run

Linux / macOS:

```bash
export DB_PASSWORD=your_password
./gradlew bootRun
```

Windows (PowerShell):

```powershell
$env:DB_PASSWORD="your_password"
.\gradlew.bat bootRun
```

Open <http://localhost:8080>. Tables are created automatically by JPA (`ddl-auto=update`); a few fictional records are added when the database is empty (`app.seed-demo-data`).

**Persistence check:** add a task → stop the app (Ctrl+C) → start it again → the task is still there, because it is stored in PostgreSQL.

## 6. Data model

```
subjects (1) ────────< (N) study_tasks
  id  PK                    id          PK
  name UNIQUE, NOT NULL     title       NOT NULL
                            description
                            status      TODO | IN_PROGRESS | DONE
                            due_date
                            subject_id  FK → subjects.id, NOT NULL
```

- **Primary key:** `id` uniquely identifies a row in each table.
- **Foreign key:** `study_tasks.subject_id` points to `subjects.id`; a task cannot exist without a subject.
- **Relationship:** one subject has many tasks (`@ManyToOne` in `StudyTask`). A subject that still has tasks cannot be deleted (HTTP 409).

## 7. REST API

| Method | URL | Description | Success |
| --- | --- | --- | --- |
| GET | `/api/tasks?status=&subjectId=` | list tasks (filters optional) | 200 |
| GET | `/api/tasks/{id}` | one task | 200 / 404 |
| POST | `/api/tasks` | create task | 201 |
| PUT | `/api/tasks/{id}` | update task | 200 / 404 |
| DELETE | `/api/tasks/{id}` | delete task | 204 / 404 |
| GET | `/api/subjects` | list subjects | 200 |
| POST | `/api/subjects` | create subject | 201 / 409 duplicate |
| DELETE | `/api/subjects/{id}` | delete subject | 204 / 409 has tasks |
| GET | `/api/stats` | aggregates for the chart | 200 |

Errors are JSON: `{ "timestamp", "status", "error", "message", "fieldErrors" }`. Validation errors → 400, unknown id → 404, conflicts → 409.

### Sample requests

```bash
# create
curl -X POST http://localhost:8080/api/tasks -H "Content-Type: application/json" \
  -d '{"title":"Write README","description":"Midterm","status":"TODO","dueDate":"2026-12-20","subjectId":1}'

# update
curl -X PUT http://localhost:8080/api/tasks/1 -H "Content-Type: application/json" \
  -d '{"title":"Write README","status":"DONE","dueDate":"2026-12-20","subjectId":1}'

# list, filter, delete, statistics
curl "http://localhost:8080/api/tasks?status=DONE"
curl -X DELETE http://localhost:8080/api/tasks/1
curl http://localhost:8080/api/stats

# invalid data -> 400 with fieldErrors
curl -i -X POST http://localhost:8080/api/tasks -H "Content-Type: application/json" -d '{"title":"","subjectId":null}'
```

## 8. Validation, errors, security

- Server-side validation with Bean Validation (`@NotBlank`, `@Size`, `@NotNull`); the form also checks required fields.
- `GlobalExceptionHandler` returns clear JSON errors; unexpected errors do not leak stack traces.
- If the backend is down, the page shows "Cannot reach the server…".
- Frontend inserts data with `textContent` (no HTML injection).
- No credentials in the repository; no login is implemented.

## 9. Visualization

`GET /api/stats` calculates, using SQL `GROUP BY` queries:

- tasks per status (`COUNT` grouped by `status`),
- tasks per subject (`COUNT` per subject, including subjects with 0 tasks),
- completion % = DONE tasks ÷ all tasks × 100.

The page shows these as summary cards and two bar charts.

## 10. Sources and permitted assistance

- Spring Boot, Spring Data JPA, Hibernate Validator and PostgreSQL documentation.
- **AI assistance:** parts of this project were generated with an AI assistant (Claude). _Confirm with your instructor that this is allowed and describe exactly what was used and how you reviewed and understood it._
- Laboratory code reused: _list here, or write "none"_.
