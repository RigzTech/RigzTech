# Build a JSON REST API with Python and SQLite—Without Installing a Framework

**A hands-on tutorial for developers who want to understand what happens between an HTTP request and a database row.**

A REST API is often introduced through a framework: install a package, add a route decorator, return a dictionary, and let the framework handle the rest. That is convenient, but it can hide the mechanics that matter when an API misbehaves.

In this tutorial, we will build a small task-management API using Python's standard library and SQLite. The implementation supports creating, listing, retrieving, updating, and deleting tasks. It validates input, returns useful HTTP status codes, and paginates list results. No third-party package is required.

The goal is not to replace a mature framework. Python's `http.server` is useful for learning and controlled prototypes, but a public production service should use a maintained application server and a framework with appropriate security, observability, and deployment support.

## What we are building

Each task has an integer ID, a required title limited to 160 characters, a completion flag, and a database-generated timestamp.

| Method | Path | Purpose |
|---|---|---|
| GET | `/tasks` | List tasks; supports `q`, `limit`, and `offset` |
| POST | `/tasks` | Create a task |
| GET | `/tasks/{id}` | Retrieve one task |
| PATCH | `/tasks/{id}` | Update its title or completion state |
| DELETE | `/tasks/{id}` | Delete a task |

Unknown routes and missing records return `404`; invalid input returns `400`.

## 1. Create the project

You need Python 3.10 or newer. Create a directory with an `app.py` file. The application uses only modules included with Python: `http.server`, `sqlite3`, `json`, `os`, and `urllib.parse`.

## 2. Create the database

SQLite stores data in a local file and does not require a separate database server.

```python
import sqlite3
import os

DB_PATH = os.environ.get("TASK_API_DB", "tasks.db")

def connect():
    connection = sqlite3.connect(DB_PATH)
    connection.row_factory = sqlite3.Row
    return connection

def initialize_database():
    with connect() as db:
        db.execute("""
            CREATE TABLE IF NOT EXISTS tasks (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                title TEXT NOT NULL CHECK(length(title) BETWEEN 1 AND 160),
                completed INTEGER NOT NULL DEFAULT 0 CHECK(completed IN (0, 1)),
                created_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP
            )
        """)
```

`sqlite3.Row` allows rows to be converted into dictionaries for JSON serialization. Database constraints provide a second layer of validation if application-level checks are bypassed. The `TASK_API_DB` environment variable also lets tests use a temporary database rather than modifying local development data.

## 3. Convert HTTP requests into JSON responses

`BaseHTTPRequestHandler` dispatches requests to methods such as `do_GET`, `do_POST`, and `do_DELETE`. Keep response formatting in one helper so every endpoint returns a consistent content type and content length.

```python
class TaskHandler(BaseHTTPRequestHandler):
    def send_json(self, status, payload):
        body = json.dumps(payload).encode("utf-8")
        self.send_response(status)
        self.send_header("Content-Type", "application/json; charset=utf-8")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)
```

A response has three important parts: status code, headers, and body. Explicitly setting the content type makes the API contract clear to browsers, mobile clients, and other services.

Request bodies should also be parsed defensively. Reject malformed JSON, non-object JSON values, and unexpectedly large payloads. The complete reference implementation limits request bodies to 16 KB.

## 4. Implement the collection endpoint

A list endpoint becomes more useful when it supports pagination and search. A client can request `/tasks?limit=10&offset=20&q=report` to retrieve a page of matching tasks.

```python
params = parse_qs(urlparse(self.path).query)
limit = int(params.get("limit", ["20"])[0])
offset = int(params.get("offset", ["0"])[0])
search = params.get("q", [""])[0].strip()

rows = db.execute(
    "SELECT * FROM tasks WHERE title LIKE ? ORDER BY id DESC LIMIT ? OFFSET ?",
    (f"%{search}%", limit, offset),
).fetchall()
```

The SQL uses placeholders for values. User input is passed separately from the SQL statement and is treated as data rather than executable SQL. Do not concatenate a search string into a query.

Validate pagination bounds as well. A limit between 1 and 100 prevents a client from requesting an unbounded result set, while a non-negative offset avoids invalid pagination requests. Include a total count in the response so a frontend can calculate the number of pages.

## 5. Create and update records safely

For `POST /tasks`, require a non-empty title and trim whitespace before inserting it:

```python
cursor = db.execute(
    "INSERT INTO tasks (title) VALUES (?)",
    (title.strip(),),
)
```

Return the new record with `201 Created` and its database-generated ID. For `PATCH`, allow only the fields `title` and `completed`. Build the update clause from this fixed allowlist, and keep values parameterized. SQL placeholders protect values, not column names; never accept arbitrary column names from a request.

If an update or delete affects no row, return `404 Task not found`. Otherwise, return the updated record or a success message.

## 6. Run the API

Run the complete reference implementation with:

```bash
python app.py
```

The server listens at `http://127.0.0.1:8000` and creates `tasks.db` in the current directory.

Create a task:

```bash
curl -i -X POST http://127.0.0.1:8000/tasks \
  -H "Content-Type: application/json" \
  -d '{"title":"Prepare quarterly report"}'
```

List tasks:

```bash
curl "http://127.0.0.1:8000/tasks?limit=10&offset=0&q=quarterly"
```

Mark a task complete:

```bash
curl -X PATCH http://127.0.0.1:8000/tasks/1 \
  -H "Content-Type: application/json" \
  -d '{"completed":true}'
```

## 7. Common failure cases

**The address is already in use.** Another process is listening on port 8000. Stop that process or change the port passed to the server.

**A request returns `400`.** Check that the body is a valid JSON object and that the title and pagination values meet the documented constraints.

**A request returns `404`.** Confirm the route and task ID. The JSON error message distinguishes an unknown route from a missing task.

**The database appears empty after restarting.** Confirm that the application uses the same working directory, or set `TASK_API_DB` to an explicit file path. Relative SQLite paths are resolved from the process's current directory.

## What we learned—and what to improve next

A framework can make routing and validation concise, but the underlying responsibilities remain: parse the request, validate input, execute a safe database operation, and return a predictable response. Understanding those steps makes it easier to reason about failures and test endpoints.

This example is intentionally small. Before exposing a real service publicly, add authentication and authorization, structured logging, rate limiting, database migrations, stronger monitoring, and a production-grade server. For larger datasets, review indexes and query plans; cursor-based pagination may be more appropriate than large offsets.

The accompanying reference implementation and integration tests provide a runnable version of the concepts in this tutorial.
