# Signal — Smart Task Manager

A small full-stack project that combines all four roles in one app:

- **AI/ML** — a TF-IDF + Logistic Regression model reads each task's title and
  description and predicts how urgent it sounds (`high` / `medium` / `low`),
  with a confidence score.
- **Backend** — a FastAPI service exposing REST endpoints for creating,
  listing, completing, and deleting tasks, with the ML model wired in.
- **Full stack** — a React frontend that talks to the FastAPI backend over
  `fetch`, so the whole request/response loop is real, not mocked.
- **UI/UX** — a designed interface (not a default template): a dark "control
  room" palette, a signature "signal meter" component that visualizes the
  model's confidence like a VU meter, and copy written for the product.

## Project structure

```
smart-task-manager/
├── backend/
│   ├── main.py            FastAPI app + ML model (trains at startup)
│   └── requirements.txt
├── frontend/
│   └── index.html         Single-file React app (no build step needed)
└── README.md
```

## Running it

**1. Backend**

```bash
cd backend
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

This starts the API at `http://localhost:8000`. The ML model trains once,
in memory, when the server starts (takes under a second — it's a small
demo dataset in `main.py`).

**2. Frontend**

Just open `frontend/index.html` directly in a browser (double-click it,
or run any static server, e.g. `python -m http.server` from the `frontend`
folder). It loads React from a CDN, so there's no `npm install` step.

Make sure the backend is running first — the app will show a message if
it can't reach `http://localhost:8000`.

## How the ML part works

`backend/main.py` trains a `TfidfVectorizer` + `LogisticRegression` on 36
example task descriptions labeled `high`, `medium`, or `low` urgency. When
you add a task, the combined title + description is vectorized and scored;
the predicted label and confidence come back with the task and drive both
the sort order and the signal-meter bars in the UI.

To make it smarter, swap the inline training data for a saved model
(`joblib.dump` / `joblib.load`) trained on real, larger, labeled data, or
call out to an LLM API instead of a local classifier.

## Extending it

- Swap the in-memory `tasks_db` list for SQLite or Postgres.
- Add user accounts and auth (FastAPI has good support for OAuth2/JWT).
- Add a `/retrain` endpoint that takes user corrections and improves the model.
- Move the frontend to a proper Vite/React build once it grows past one file.
