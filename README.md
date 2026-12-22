# AuraHR

An HR portal prototype with a React front end and a FastAPI back end. It covers leave requests, attendance, performance reviews and a simple helpdesk.

## Features

- Submit leave requests, and approve or reject them
- Attendance check-in and history
- Performance reviews
- Helpdesk that answers common HR questions using keyword rules
- Dashboard with summary figures
- Employee records through the API

## Tech stack

React 19, Vite, Lucide icons, Python, FastAPI, JSON files for storage

## How to run

Back end:

```bash
cd backend
pip install -r requirements.txt
uvicorn main:app --reload
```

Front end, in a second terminal (Node.js 20.19+ or 22.12+):

```bash
cd frontend
npm install
npm run dev
```

The dev server forwards `/api` calls to `localhost:8000`.

## Notes

- Prototype with one demo user and no login.
- [`AuraHR_Implementation_Plan.md`](AuraHR_Implementation_Plan.md) describes the intended design. Its Supabase database and LLM helpdesk haven't been built.
- The back end logs visitor IP addresses to `backend/data/visits.json`. Don't commit that file after running it.
