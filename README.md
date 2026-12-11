# Quick Notes Application

A simple web-based note-taking application where users can create and view notes. It is built for users who want a lightweight application to save short notes and access them later.

![Screenshot](screenshot.png)

## Built with

- Python
- Flask
- SQLite
- HTML
- CSS
- JavaScript (Fetch API)

## Run it on your computer

**Requirements:** Python 3.10 or newer.

### Windows (PowerShell)

```powershell
cd starter
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python app.py
```

### macOS / Linux

```bash
cd starter
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python app.py
```

Open http://127.0.0.1:5000 in your browser.

## API

| Method | Path | What it does |
|---|---|---|
| GET | `/notes` | Retrieves all notes, newest first |
| POST | `/notes` | Saves a note using JSON: `{"text": "..."}` |

## How I tested it

I tested the application manually and using the supplied `check_notes.py` checker.

**Initial checker results:**
- 7 passed, 0 failed.
- Verified retrieving notes, saving notes, input validation, response status codes, and newest-first ordering.

**After-restart checker results:**
- 2 passed, 0 failed.
- Verified that previously saved notes remain available after restarting the Flask server.

## Project structure

```text
virtualworks-full-stack-development-task-1/
│
├── README.md
├── api_contract.md
├── check_notes.py
├── curl_tests.md
├── sqlite_guide.md
├── request_flow.png
│
└── starter/
    ├── app.py
    ├── requirements.txt
    ├── notes.db
    └── static/
        ├── index.html
        ├── app.js
        └── style.css
```

## What I learned

- Creating backend applications using Flask.
- Connecting Python applications to SQLite databases.
- Creating GET and POST API endpoints.
- Validating user input and handling errors.
- Using JavaScript Fetch API to communicate with a backend.
- Displaying dynamic data on a webpage.
- Testing APIs and verifying database persistence after a server restart.

## Credits

- Starter project and task instructions: VirtualWorks.
- No external images, icons, or third-party code used.