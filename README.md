# Task Manager API

A REST API built with Python, FastAPI and SQLite that supports CRUD operations on tasks, with input validation and error handling.

## Setup
pip install -r requirements.txt
uvicorn main:app --reload

Open http://127.0.0.1:8000/docs for interactive API docs.

## Endpoints
- POST /tasks - create a task
- GET /tasks - list tasks
- GET /tasks/{id} - get one task
- PUT /tasks/{id} - update a task
- DELETE /tasks/{id} - delete a task
