# theTutor

A full-stack learning workspace where students can sign in, browse a course catalog, and work through course modules. Built with FastAPI and SQLite.

## Features

- **Sign-in & session persistence:** Manual login (bcrypt password verification) and Google sign-in via OAuth2, with session_user_id stored in browser localStorage
- **Course catalog (Explore & Home):** Browse courses from SQLite, filter by role or keyword on Explore, and jump into modules or practice labs from the home slider and assessments page
- **Course content and modules:** View course syllabi and open interactive workspace modules with step-by-step instructions and a live code/preview sandbox
- **Progress tracking:** Records completed modules in SQLite (POST /api/complete-module) and displays completed badges on course modules
- **Profile page:** View user profile details and active session state
- **Auth gate:** Frosted/blurred UI overlay for unauthenticated visitors while keeping header navigation usable

## Tech Stack

- **Backend:** FastAPI, Uvicorn, Pydantic, HTTPX, python-dotenv
- **Database:** SQLite (sqlite3)
- **Frontend:** HTML, CSS (Flexbox/Grid, glassmorphism), vanilla JavaScript
- **Auth:** Manual credentials (bcrypt) and Google OAuth2

## Getting Started

1. Clone the repo
   git clone https://github.com/shreyaCoding225/theTutor.git
   cd theTutor

2. Create and activate a virtual environment
   python -m venv fastapi-env
   # Windows: .\fastapi-env\Scripts\Activate.ps1
   # Mac/Linux: source fastapi-env/bin/activate

3. Install dependencies
   pip install -r requirements.txt

4. Add a .env file with your Google OAuth credentials
   GOOGLE_CLIENT_ID=...
   GOOGLE_CLIENT_SECRET=...

5. Initialize/seed the database, then run the server
   uvicorn main:app --reload

Open http://127.0.0.1:8000
