# Repository instructions

## Project overview

- This repository is a small GitHub Skills exercise for a Mergington High School extracurricular activities web application.
- The runtime is a FastAPI application in `src/app.py`.
- The browser UI is plain HTML, CSS, and JavaScript under `src/static/`.
- Activity data is stored only in the in-memory `activities` dictionary in `src/app.py`; restarting the server resets all changes.
- The repository also contains GitHub Skills exercise automation under `.github/steps/` and `.github/workflows/*-step.yml`.

## Architecture and contracts

- Keep `src/app.py` as the single FastAPI application module unless the user explicitly requests a larger architecture.
- Preserve the existing API contract unless the task explicitly changes it:
  - `GET /activities` returns the complete `activities` dictionary.
  - `POST /activities/{activity_name}/signup?email=<email>` adds an email to that activity's `participants` list.
  - `GET /` redirects to `/static/index.html`.
- Activity names are dictionary keys and must be URL-encoded by the frontend when used in a path.
- Email addresses are query parameters and must be URL-encoded by the frontend.
- Use `fastapi.HTTPException` for expected API errors and keep the existing JSON `detail` error shape.
- Keep static files mounted at `/static`; the frontend uses relative paths such as `/activities` and `/static/index.html`.
- Do not introduce a database or persistence layer unless the user explicitly requests it.

## Development commands

- The devcontainer uses Python 3.13 and runs `pip install -r requirements.txt` after creation.
- The canonical debug configuration launches `uvicorn src.app:app --reload --reload-include src/static/*`.
- From the repository root, use:
  - `uvicorn src.app:app --reload --reload-include 'src/static/*'` for development.
  - `python -m compileall src` for a quick syntax check.
  - `python -c "from src.app import app; print(app.title)"` for an import smoke test.
- `src/README.md` contains the original exercise-specific setup and API documentation; update it when a user-requested change alters setup or API behavior.
- The current `requirements.txt` contains FastAPI, Uvicorn, HTTPX, and Watchfiles. It does not currently contain pytest.

## Validation and tests

- Run the smallest relevant validation after a change.
- For Python changes, run `python -m compileall src` and an import smoke test.
- For API behavior changes, start the app and exercise the affected endpoint with `curl`, or add focused FastAPI TestClient tests.
- For frontend changes, inspect the browser behavior through the running app and verify loading, signup success, signup error, and message visibility where relevant.
- Existing tests are not present in the current repository. If you add tests, place them under `tests/`, use pytest, add `pytest` to `requirements.txt`, and keep tests focused on behavior rather than implementation details.
- Do not claim that tests pass when no test suite was run.

## Coding conventions

- Follow the existing style in each file: PEP 8-style Python, four-space indentation, and simple vanilla JavaScript.
- Keep the current simple, educational structure. Avoid adding frameworks, abstractions, dependency injection, or a service layer for small changes.
- Preserve the in-memory model and the existing activity/participant data shape:
  - activity name -> object
  - object fields: `description`, `schedule`, `max_participants`, `participants`
  - `participants` -> list of student email strings
- Validate activity existence before modifying it.
- Preserve the existing response shapes unless the task explicitly requires a change.
- In JavaScript, use `fetch`, `async`/`await`, DOM APIs, and `addEventListener` consistent with the current frontend.
- When rendering API-provided text, prefer `textContent` or DOM element creation over `innerHTML` to avoid introducing XSS.
- Keep URL path and query parameters encoded with `encodeURIComponent`.
- Keep browser-facing errors understandable and keep console logging for caught network or parsing failures.
- Add only dependencies that are necessary for the requested behavior; update `requirements.txt` when a dependency is added.

## Exercise repository boundaries

- `.github/steps/*.md` are the GitHub Skills exercise instructions.
- `.github/workflows/*-step.yml` implement exercise progress checks.
- Do not edit exercise steps or workflow checks unless the user explicitly asks to change the exercise itself.
- Do not remove or rewrite exercise automation merely to make a feature change pass.
- The exercise workflow checks branch names and changed files for specific steps; preserve those paths and behavior when the task concerns the exercise.

## Agent workflow

- Read the relevant backend, frontend, documentation, and workflow files before editing.
- Make the smallest complete change that satisfies the request.
- Preserve unrelated existing behavior and existing user changes.
- Prefer explicit, readable code over speculative abstractions.
- For behavior changes, add focused tests when the repository's test setup supports it; otherwise state that tests were not added and perform the available smoke validation.
- After editing, inspect the diff and verify the exact requested behavior.
- Surface validation failures and missing tools explicitly; do not present fallback checks as a successful test run.
