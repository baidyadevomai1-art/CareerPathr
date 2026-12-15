# CareerPathr: Goal Oriented Planner

A Python project that helps you set goals, break them into tasks, and track real progress.
It ships in two forms that share the same logic and the same JSON data file:

- **Web app**: Flask backend (REST API) plus an HTML/CSS/JS frontend.
- **Console app**: the original menu-driven terminal interface.

Built for Narsimha Reddy Engineering College as a Python project using lists, dictionaries,
loops, file handling (JSON) and modular design.

## Features
- **Goal Manager**: create, view, edit and delete goals (title, description, category, priority, target date).
- **Task Manager**: split a goal into tasks with optional due dates; tick them off.
- **Progress Tracker**: completion % per goal and overall, auto status (Not Started / In Progress / Completed), overdue flags.
- **Reports**: summary counts, per-goal checklists, filters by category/status/priority, download as `.txt`.
- **Persistent storage**: every change is saved to `backend/data/goals.json` (atomic writes, corrupt files are backed up).
- **Input validation** everywhere, so bad input never crashes the app.

## Folder structure
```
CareerPathr/
├── backend/
│   ├── app.py               Flask API, also serves the frontend
│   ├── cli.py               Console version
│   ├── requirements.txt
│   ├── core/
│   │   ├── goal_manager.py      goal create/read/update/delete
│   │   ├── task_manager.py      task add/update/delete
│   │   ├── progress_tracker.py  percentages, status, overdue
│   │   ├── reports.py           summaries, filters, text export
│   │   ├── storage.py           JSON load/save
│   │   └── utils.py             validation, dates, formatting
│   ├── data/
│   │   └── sample_data.json     demo goals (copy to goals.json to try them)
│   └── tests/test_core.py       unit and API tests
├── frontend/
│   ├── index.html
│   ├── style.css
│   └── app.js
├── run.sh / run.bat         one-command start
└── README.md
```

## Run the web app
Requires Python 3.9+.

**Windows:** double-click `run.bat`  
**macOS / Linux:** `./run.sh`

Or manually:
```
cd backend
pip install -r requirements.txt
python app.py
```
Open http://127.0.0.1:5000

To start with demo data: copy `backend/data/sample_data.json` to `backend/data/goals.json`.

## Run the console app
```
cd backend
python cli.py
```
The console app only uses the Python standard library, so it needs no install.

## Run the tests
```
cd backend
python -m unittest discover tests
```

## API reference
| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/goals?category=&status=&priority=` | List goals (filters optional) |
| POST | `/api/goals` | Create goal `{title, description, category, priority, target_date}` |
| GET / PUT / DELETE | `/api/goals/<id>` | Read, update, delete a goal |
| POST | `/api/goals/<id>/tasks` | Add task `{title, due}` |
| PUT / DELETE | `/api/goals/<id>/tasks/<task_id>` | Update (`title`, `due`, `done`) or delete a task |
| GET | `/api/progress` | Summary and overall progress |
| GET | `/api/report` | Plain-text report |
| GET | `/api/report/download` | Report as a `.txt` download |

Errors return JSON `{"error": "..."}` with status 400 (invalid input) or 404 (not found).

## Tech stack
Python 3, Flask, JSON file storage, HTML/CSS/JavaScript, Git and GitHub, Visual Studio Code.

## Future scope
User accounts, reminders by email, recurring tasks, charts, and a database (SQLite) in place of JSON.
