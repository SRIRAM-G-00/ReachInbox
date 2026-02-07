# ReachInbox Full‑Stack Email Scheduler

## Overview
This project is a production‑style email scheduler built with:
- **Backend:** Express + TypeScript
- **Queue:** BullMQ with Redis
- **Database:** PostgreSQL
- **Frontend:** Next.js + Tailwind CSS
- **SMTP:** Ethereal Email

The system schedules emails, persists jobs, and sends them using a worker with concurrency and rate limiting.

---

## Architecture

Frontend (Next.js)  
→ REST API (Express + TypeScript)  
→ PostgreSQL (email storage)  
→ Redis + BullMQ (job scheduling)  
→ Worker (email sender)  
→ Ethereal SMTP  

---

## Features

- Google OAuth login
- Schedule emails at a specific time
- Persistent BullMQ delayed jobs
- Worker concurrency
- Minimum delay between emails
- Hourly rate limiting
- Dashboard for scheduled and sent emails
- Survives server restarts

---

## Tech Stack

### Backend
- Node.js
- Express.js
- TypeScript
- BullMQ
- Redis
- PostgreSQL

### Frontend
- Next.js
- TypeScript
- Tailwind CSS
- NextAuth (Google OAuth)

---

## Environment Variables

### Backend (.env)

```
PORT=4000
DATABASE_URL=postgres://user:pass@localhost:5432/emaildb
REDIS_HOST=localhost
REDIS_PORT=6379

WORKER_CONCURRENCY=5
MIN_DELAY_MS=2000
MAX_EMAILS_PER_HOUR=200
```

### Frontend (.env.local)

```
NEXTAUTH_URL=http://localhost:3000
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
```

---

## Docker Setup

Run Redis and PostgreSQL:

```
docker-compose up -d
```

---

## Running the Backend

```
cd backend
npm install
npm run dev
```

---

## Running the Worker

```
npm run worker
```

---

## Running the Frontend

```
cd frontend
npm install
npm run dev
```

---

## API Endpoints

### Schedule Emails
`POST /api/emails/schedule`

Body:
```
{
  "subject": "Hello",
  "body": "Test email",
  "recipients": ["a@test.com"],
  "startTime": "2026-02-10T10:00:00Z"
}
```

### Get Scheduled Emails
`GET /api/emails/scheduled`

### Get Sent Emails
`GET /api/emails/sent`

---

## Concurrency & Rate Limiting

### Worker Concurrency
Configured via:
```
WORKER_CONCURRENCY=5
```

### Minimum Delay Between Emails
Implemented using BullMQ limiter:
```
MIN_DELAY_MS=2000
```
This ensures at least **2 seconds between each email**.

### Hourly Rate Limit
```
MAX_EMAILS_PER_HOUR=200
```
- Implemented using Redis counters
- Key format:
```
email_limit:{sender}:{YYYYMMDDHH}
```
- If limit exceeded:
  - Job is **rescheduled to next hour**
  - No job is dropped

---

## Persistence Behavior

- All jobs stored in Redis via BullMQ
- Email records stored in PostgreSQL
- After server restart:
  - Scheduled jobs remain in Redis
  - Worker resumes processing automatically
- Idempotency ensured using:
```
jobId = emailId
```

---

## Handling High Load (1000+ emails)

- Jobs are queued as delayed jobs
- Worker processes with concurrency
- Rate limit ensures hourly cap
- Excess jobs are rescheduled automatically

---

## Project Structure

```
backend/
frontend/
docker-compose.yml
README.md
```

---

## Submission Instructions

1. Extract the zip
2. Run docker-compose
3. Start backend
4. Start worker
5. Start frontend
6. Login via Google
7. Schedule emails from dashboard

---

## Notes

- Uses Ethereal SMTP for safe testing
- Designed to simulate real-world email systems
