# Test a Python REST API Through Real HTTP Requests

**Use Python's built-in `unittest` and a temporary SQLite database to verify behavior—not just whether the server starts.**

An API can return `200 OK` and still be wrong. It might omit a field, accept invalid data, return a misleading result count, or expose records that do not match a search. A reliable test suite checks the contract clients depend on: status codes, response bodies, validation rules, and persistence behavior.

This tutorial tests a small task API implemented with Python's standard library and SQLite. It uses actual HTTP requests against a local server running on an ephemeral port. There is no external test framework and no separate database server.

## Why test through HTTP?

A unit test of a helper function is useful, but it does not prove that the whole request path works. An integration test exercises several pieces together:

1. The HTTP server receives a request.
2. The handler parses the method, path, query string, headers, and body.
3. The application validates the input.
4. SQLite reads or changes the record.
5. The handler serializes the response and sends the status code.

That is close to what a frontend or mobile application experiences when it calls the API.

## 1. Isolate the test database

Tests should not depend on a developer's existing database. The application reads its SQLite path from the `TASK_API_DB` environment variable, so the test suite creates a temporary directory and points the app at a database inside it.

```python
@classmethod
def setUpClass(cls):
    cls.temp_dir = tempfile.TemporaryDirectory()
    os.environ["TASK_API_DB"] = os.path.join(cls.temp_dir.name, "test.db")
    initialize_database()
```

This makes the test repeatable and prevents test records from appearing in the normal development database. The server starts once for the test class on port `0`. The operating system selects an available port, and the test reads the assigned port from `server_address` rather than assuming a particular port is free.

## 2. Start and stop the server cleanly

The test server runs in a background thread so the test process can send requests while the server handles them.

```python
cls.server = ThreadingHTTPServer(("127.0.0.1", 0), TaskHandler)
cls.base_url = f"http://127.0.0.1:{cls.server.server_address[1]}"
cls.thread = threading.Thread(target=cls.server.serve_forever, daemon=True)
cls.thread.start()
```

A matching `tearDownClass` calls `shutdown()`, closes the server socket, joins the thread, removes the temporary directory, and clears the environment variable. Cleanup matters: a test suite should not leave background servers or temporary state behind.

## 3. Make requests and decode responses consistently

The helper below keeps individual tests focused on behavior rather than repetitive HTTP setup. It also handles `HTTPError`, because `urllib` raises that exception for error status codes such as `400` and `404` even though the server has returned a valid HTTP response.

```python
def request(self, method, path, payload=None):
    data = None if payload is None else json.dumps(payload).encode()
    request = Request(
        self.base_url + path,
        data=data,
        method=method,
        headers={"Content-Type": "application/json"},
    )
    try:
        response = urlopen(request)
    except HTTPError as error:
        response = error
    body = response.read()
    return response.code, json.loads(body) if body else None
```

A useful test helper removes boilerplate without hiding the behavior under test. Every test still states the method, path, payload, expected status, and expected response data explicitly.

## 4. Test the create–read–update–delete flow

A CRUD test should verify more than the status code. It should confirm that the created record has the expected title, that filtering returns it, that an update changes the completion state, and that deletion succeeds.

```python
status, created = self.request(
    "POST", "/tasks", {"title": "Write API tutorial"}
)
self.assertEqual(status, 201)
task_id = created["id"]
self.assertEqual(created["title"], "Write API tutorial")

status, listing = self.request("GET", "/tasks?limit=10&offset=0&q=API")
self.assertEqual(status, 200)
self.assertEqual(listing["pagination"]["total"], 1)

status, updated = self.request(
    "PATCH", f"/tasks/{task_id}", {"completed": True}
)
self.assertEqual(status, 200)
self.assertEqual(updated["completed"], 1)

status, deleted = self.request("DELETE", f"/tasks/{task_id}")
self.assertEqual(status, 200)
self.assertEqual(deleted["message"], "Task deleted")
```

The test uses the ID returned by the create operation instead of assuming the next record will have a particular ID. That makes it independent of database sequence values.

## 5. Test invalid input deliberately

Validation tests matter because clients do not always send the payload a developer expects. An empty title should not be stored, and a pagination limit outside the supported range should not trigger an expensive query.

```python
status, error = self.request("POST", "/tasks", {"title": "   "})
self.assertEqual(status, 400)
self.assertIn("title", error["error"])

status, error = self.request("GET", "/tasks?limit=500")
self.assertEqual(status, 400)
self.assertIn("limit", error["error"])
```

These assertions check the response contract, not the exact wording of every sentence. That gives the implementation room to improve its messages without making the tests unnecessarily brittle.

## 6. Include a security regression test

Search endpoints are a common place for SQL injection mistakes. A vulnerable implementation might concatenate a search string directly into a SQL statement. A parameterized query treats the supplied text as a value instead.

```python
self.request("POST", "/tasks", {"title": "normal task"})
status, listing = self.request(
    "GET", "/tasks?q=%27%20OR%201%3D1%20--"
)
self.assertEqual(status, 200)
self.assertEqual(listing["items"], [])
```

The assertion verifies that the search string does not become a condition that returns unrelated rows. This is a regression test for parameterized-query behavior, not a substitute for a broader security review.

## 7. Run the suite

With `app.py` and `test_app.py` in the same directory, run:

```bash
python -m unittest -v
```

The reference suite contains three integration tests: the CRUD lifecycle, invalid input and pagination, and parameterized search behavior. The tests start their own server and use a temporary database, so the application does not need to be running separately.

## What these tests do not cover

The suite provides a useful baseline, not complete production assurance. A real service should add tests for malformed JSON, oversized request bodies, missing records, invalid update types, concurrent writes, authentication and authorization, and operational failures. It should also run against the same database engine and deployment configuration used in production when behavior depends on those details.

The key principle is to test observable contracts. A frontend developer does not care that an internal function returned the expected Python object if the HTTP endpoint sends the wrong status code or response shape. Integration tests catch errors at the boundary where other systems depend on your API.
