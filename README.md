# 🎓 theTutor

A full-stack learning workspace where students can sign in with Google, browse a course catalog, and work through course modules. Built with FastAPI and SQLite.

![theTutor screenshot](static/screenshot/1.png) 
![theTutor screenshot](static/screenshot/2.png)

## About

Student learning tools are scattered: task lists in one place, course material in another, progress somewhere else. theTutor is a small project that brings the basics into one workspace: sign in, find a course, and keep track of where you are.

I built it to learn how a complete web app fits together: authentication, a database, a REST API, and a frontend that talks to it, without relying on a heavy framework.

## Features

- **Google sign-in** using OAuth2, with the login persisted in the browser (`localStorage`)
- **Explore:** a course catalog loaded from the database
- **Course content and modules:** View course syllabi and open interactive workspace modules with step-by-step instructions and a live code/preview sandbox
- **Profile page:** View user profile details and active session state
- **Auth gate:** the dashboard is blurred for logged-out visitors, with the navbar still usable

## Tech Stack

| Layer    | Technology                                              |
| -------- | ------------------------------------------------------- |
| Backend  | FastAPI (Python 3.x) <!-- put your exact version -->    |
| Database | SQLite with SQLAlchemy                                  |
| Frontend | HTML5, CSS3 (Flexbox/Grid, glassmorphism), vanilla JS   |
| Auth     | Google OAuth2                                           |

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/shreyaCoding225/theTutor.git
cd theTutor
```

### 2. Create and activate a virtual environment

```bash
python -m venv fastapi-env

# Windows (PowerShell)
.\fastapi-env\Scripts\Activate.ps1

# macOS / Linux
source fastapi-env/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file in the project root with your Google OAuth credentials (from the [Google Cloud Console](https://console.cloud.google.com/)):

```
GOOGLE_CLIENT_ID=your_client_id
GOOGLE_CLIENT_SECRET=your_client_secret
```

<!-- Match these variable names to whatever your code (e.g. security.py) actually reads. -->

### 5. Seed the course data and run the server

```bash
python init_curriculum.py
uvicorn main:app --reload
```

Open <http://127.0.0.1:8000> in your browser.

## Project Structure

```
theTutor/
├── main.py              # FastAPI app and routes
├── security.py          # Authentication helpers
├── database.py          # Database setup
├── init_curriculum.py   # Creates the course tables
├── add_course_content.py / add_more_courses.py   # Seed course data
├── pages/               # HTML pages
└── static/              # CSS, JS, images
```

