# theTutor

A responsive full-stack learning and course workspace built with a FastAPI backend, SQLite persistence, manual (bcrypt) and Google OAuth authentication flows, and interactive course/sandbox views.

## About the Project

theTutor brings course browsing, syllabus modules, interactive lab exercises, and user session tracking together in one streamlined application without heavy framework overhead:

- API & Data Layer: A FastAPI backend paired with SQLite databases (theTutor.db and curriculum.db) for user accounts, course catalogs, module steps, and completion progress.
- Session & Route Flow: Uses browser localStorage (session_user_id) for client-side session tracking alongside dedicated pages for the home catalog slider, Explore search/filtering, course syllabi, practice assessments, and the interactive workspace.

## Key Features

- FastAPI Backend: Handles course catalog queries, module step loading, progress recording, and authentication routes.
- Course Catalog & Practice Labs: Browse courses on the home and Explore pages, inspect course modules, and launch interactive exercises from /course or /assessments.
- Interactive Workspace: Step-by-step module instructions and sandbox verification with progress persistence (POST /api/complete-module).
- Session Tracking: Stores session_user_id in localStorage to maintain active user context across pages and display completed modules.

## Project Tech Stack

- Backend: FastAPI, Uvicorn, Pydantic, HTTPX, python-dotenv
- Security & Auth: bcrypt password hashing, Google OAuth redirect flow
- Database: SQLite3 (sqlite3)
- Frontend: HTML5, CSS3 (Flexbox/Grid), Vanilla JavaScript

## Getting Started Locally

1. Clone the repository

    git clone https://github.com/shreyaCoding225/theTutor.git
    cd theTutor

2. Activate the Virtual Environment

    .\fastapi-env\Scripts\Activate.ps1

3. Install Dependencies

    pip install -r requirements.txt

4. Spin Up the Development Server

    uvicorn main:app --reload

Open your browser and navigate to http://127.0.0.1:8000 to interact with the application.