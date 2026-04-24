# 🗂️ TaskAPI — Task Management REST API

A task management REST API built with **Python** and **FastAPI**. Create projects, manage tasks, assign users, filter by status and priority — all through a clean, fully-documented API. Comes with auto-generated interactive docs out of the box.

![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=flat&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688?style=flat&logo=fastapi&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-Database-003B57?style=flat&logo=sqlite&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-2.0-red?style=flat)

---

## Features

- **Full CRUD** — Create, read, update, and delete for users, projects, and tasks
- **Task filtering** — Filter tasks by status, priority, assignee, project, or keyword search
- **Status workflow** — Tasks move through `todo → in_progress → review → done`
- **Priority levels** — `low`, `medium`, `high`, `urgent`
- **User assignment** — Assign any task to a registered user
- **Project task counts** — Every project response includes a live task count
- **Cascade deletes** — Deleting a project removes all its tasks automatically
- **Input validation** — Pydantic schemas validate every request and return clear error messages
- **Interactive API docs** — Swagger UI at `/docs` and ReDoc at `/redoc`, auto-generated with zero config
- **Persistent storage** — SQLite database via SQLAlchemy ORM, no external DB setup needed

---

## Project Structure

```
taskapi/
├── main.py                  # FastAPI app, middleware, router registration
├── requirements.txt
├── .gitignore
└── app/
    ├── db/
    │   └── database.py      # SQLAlchemy engine, session, Base, init_db
    ├── models/
    │   ├── user.py          # User ORM model
    │   ├── project.py       # Project ORM model
    │   └── task.py          # Task ORM model + status/priority enums
    ├── schemas/
    │   ├── user.py          # Pydantic request/response schemas for users
    │   ├── project.py       # Pydantic schemas for projects
    │   └── task.py          # Pydantic schemas for tasks
    └── routers/
        ├── users.py         # /users endpoints
        ├── projects.py      # /projects endpoints
        └── tasks.py         # /tasks endpoints
```

---

## Getting Started

### Requirements

- Python 3.11 or later
- pip

### Installation

```bash
# 1. Clone the repo
git clone https://github.com/YOUR_USERNAME/taskapi.git
cd taskapi

# 2. Create and activate a virtual environment
python -m venv venv
source venv/bin/activate      # macOS / Linux
venv\Scripts\activate         # Windows

# 3. Install dependencies
pip install -r requirements.txt

# 4. Start the server
uvicorn main:app --reload
```

The API is now running at **http://127.0.0.1:8000**

### Interactive Docs

Once the server is running, open your browser:

| URL | Description |
|-----|-------------|
| http://127.0.0.1:8000/docs | Swagger UI — try every endpoint interactively |
| http://127.0.0.1:8000/redoc | ReDoc — clean reference documentation |
| http://127.0.0.1:8000/ | Health check |

---

## API Reference

### Users — `/users`

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/users/` | Create a new user |
| GET | `/users/` | List all users |
| GET | `/users/{id}` | Get a user by ID |
| PATCH | `/users/{id}` | Update a user's name or email |
| DELETE | `/users/{id}` | Delete a user |

### Projects — `/projects`

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/projects/` | Create a new project |
| GET | `/projects/` | List all projects with task counts |
| GET | `/projects/{id}` | Get a project by ID |
| GET | `/projects/{id}/tasks` | List all tasks for a project |
| PATCH | `/projects/{id}` | Update a project |
| DELETE | `/projects/{id}` | Delete a project and all its tasks |

### Tasks — `/tasks`

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/tasks/` | Create a new task |
| GET | `/tasks/` | List tasks (with optional filters) |
| GET | `/tasks/{id}` | Get a task with assignee details |
| PATCH | `/tasks/{id}` | Update any task fields |
| PATCH | `/tasks/{id}/status` | Quick-update just the task status |
| DELETE | `/tasks/{id}` | Delete a task |

#### Task filter query parameters

```
GET /tasks/?status=in_progress&priority=high&search=login
GET /tasks/?assignee_id=2&project_id=1
```

---

## Example Usage

### Create a user
```bash
curl -X POST http://127.0.0.1:8000/users/ \
  -H "Content-Type: application/json" \
  -d '{"username": "jsmith", "email": "j@example.com", "full_name": "Jane Smith"}'
```

### Create a project
```bash
curl -X POST http://127.0.0.1:8000/projects/ \
  -H "Content-Type: application/json" \
  -d '{"name": "Website Redesign", "description": "Full frontend overhaul"}'
```

### Create and assign a task
```bash
curl -X POST http://127.0.0.1:8000/tasks/ \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Design new landing page",
    "priority": "high",
    "project_id": 1,
    "assignee_id": 1
  }'
```

### Move a task to in_progress
```bash
curl -X PATCH "http://127.0.0.1:8000/tasks/1/status?new_status=in_progress"
```

---

## Built With

| Technology | Role |
|---|---|
| Python 3.11+ | Core language |
| FastAPI | Web framework — routing, validation, auto-docs |
| SQLAlchemy 2.0 | ORM — database models and queries |
| Pydantic v2 | Request/response validation and serialization |
| SQLite | Lightweight persistent database (file-based, no setup) |
| Uvicorn | ASGI server |

---

## What I Learned

- Structuring a production-style Python API across models, schemas, and routers
- Using SQLAlchemy 2.0's modern `Mapped` / `mapped_column` style for type-safe ORM models
- Writing Pydantic v2 schemas for clean separation between database models and API contracts
- Implementing the dependency injection pattern with FastAPI's `Depends()` for database sessions
- Building reusable query helpers and keeping router functions focused and readable
- Using enums for constrained fields like status and priority so invalid values are rejected at the schema level
- Leveraging FastAPI's auto-generated OpenAPI documentation as a zero-effort live demo
