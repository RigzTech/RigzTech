# Technical Writing Samples

Original, practical software engineering tutorials by Fredrick Arara.

These portfolio samples demonstrate technical explanation, implementation-oriented writing, and testing. They are tutorial drafts prepared for portfolio review, not previously published articles.

## Articles

1. [Build a JSON REST API with Python and SQLite—Without Installing a Framework](01-build-json-rest-api-python-sqlite.md)
2. [Test a Python REST API Through Real HTTP Requests](02-test-python-rest-api-with-unittest.md)

The runnable reference implementation and integration tests are included in the `task-api/` directory.

## Run the project

Requires Python 3.10+; no third-party dependencies.

```bash
cd task-api
python -m unittest -v
python app.py
```

The examples are educational. Before exposing a real service publicly, add authentication, authorization, rate limiting, structured logging, a production-grade server, migrations, and operational monitoring.
