# DAY1-OF-FAST-API

FastAPI is a modern, high-performance Python web framework for building APIs using standard Python type hints.
It provides automatic data validation with Pydantic and generates interactive API docs (Swagger UI and ReDoc) out of the box.
Built on Starlette and ASGI, it supports `async`/`await` for fast, concurrent request handling.

## Types in FastAPI

- **Standard Python Type Hints**: Uses `int`, `str`, `float`, `bool`, `list`, `dict`, and `Optional` / `|` for automatic type conversion and validation.
- **Path & Query Parameters**: Values passed in the URL path (e.g., `/items/{item_id}`) or query string (e.g., `?skip=0&limit=10`).
- **Request Body (Pydantic Models)**: Structured JSON payloads validated using `pydantic.BaseModel` classes.
- **Headers, Cookies, Forms & Files**: Typed helpers (`Header`, `Cookie`, `Form`, `UploadFile`) for handling HTTP metadata and uploads.
- **Response Types**: Supports returning Python dicts, Pydantic `response_model` schemas, and `JSONResponse` / `HTMLResponse`.
