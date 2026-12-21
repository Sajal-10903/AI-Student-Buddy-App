# AI Student Buddy

An adaptive learning platform: generate quizzes on any topic, turn PDFs into summaries, flashcards and quizzes, and let the difficulty adjust to your scores.

## Features

- AI quiz generation: any topic, three difficulty levels (easy, medium, hard), multiple-choice questions with explanations, powered by Gemini.
- PDF learning: upload a PDF, then generate a summary, flashcards or a quiz from its text. Past PDFs are kept in history and can be regenerated.
- Adaptive difficulty: the next quiz difficulty is suggested from your last score; you can accept or override the suggestion.
- Performance dashboard: score line chart with difficulty markers, history table and KPIs.
- Authentication: register/login with hashed passwords (bcrypt), JWT access token (15 min) and refresh token (7 days).
- Output storage: every AI-generated file is saved to disk with a metadata block and can be listed and downloaded.

## Adaptive difficulty

The adaptive logic is intentionally simple and transparent (rule-based, not a learned model):

| Last quiz score | Next difficulty |
|---|---|
| 75% or higher | one level up (capped at hard) |
| below 50% | one level down (floored at easy) |
| 50% to 74% | stay at the same level |

Each result stores a reward value (`score / 100`) with the suggestion, plus the user's decision (accept or override), which builds a history for the charts and for a possible future learned policy.

## Architecture

```mermaid
flowchart LR
    U[React + Vite SPA] -->|REST + JWT| R[Express routes]
    R --> S[Services: quiz grading, PDF, output files]
    S --> G[Gemini]
    S --> DB[(PostgreSQL via Drizzle ORM)]
    S --> F[output/ folder: generated_files, saved_results]
```

- Routes handle HTTP only: parse, validate, respond.
- Services hold business logic: AI calls, grading, file I/O.
- PostgreSQL stores users, quizzes, results, PDFs and performance history.

**Tech stack**

| Area | Technology |
|---|---|
| API | Node.js, Express 5, TypeScript |
| AI | Google Gemini (`@google/genai`) |
| Database | PostgreSQL, Drizzle ORM |
| Auth | JWT, bcryptjs |
| PDF handling | multer (upload), pdf-parse (text extraction) |
| Frontend | React, Vite, TypeScript, Zustand, TanStack Query, Recharts, wouter |
| Monorepo | pnpm workspaces |

**Frontend pages:** Landing, Auth, Dashboard, Generate Quiz, Take Quiz, Results, PDF Learning, PDF History, PDF Summary, Flashcards, Profile.

## API

**Authentication**

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a new user |
| POST | `/api/auth/login` | Log in, get JWT tokens |
| POST | `/api/auth/refresh` | Refresh the access token |

**Quiz and PDF learning**

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/quiz/generate` | Generate a quiz from a topic and difficulty |
| POST | `/api/quiz/submit` | Submit answers, get a graded result |
| POST | `/api/pdf/upload` | Upload a PDF and extract text |
| GET | `/api/pdf/` | List the user's PDFs |
| GET | `/api/pdf/:id` | Get one PDF's metadata |
| POST | `/api/pdf/:id/summarize` | Generate an AI summary |
| POST | `/api/pdf/:id/flashcards` | Generate flashcards |
| POST | `/api/pdf/:id/quiz` | Generate a quiz from the PDF |

**Results, profile, adaptive learning, output history**

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/results/` | List results |
| GET | `/api/results/:id` | One result with feedback |
| GET | `/api/profile/` | User profile and topic stats |
| POST | `/api/adaptive/suggest` | Compute next-difficulty suggestion after a result |
| POST | `/api/adaptive/decide` | Accept or override the suggestion |
| GET | `/api/adaptive/history` | Performance history for charts |
| GET | `/api/adaptive/next-difficulty` | Recommended difficulty for the next quiz |
| GET | `/api/output-history` | List generated files, newest first |
| GET | `/api/output-history/download/:subdir/:filename` | Download a generated file |

## Setup

Requirements: Node.js, pnpm, PostgreSQL, a Gemini API key.

```bash
git clone https://github.com/Sajal-10903/AI-Student-Buddy-App.git
cd AI-Student-Buddy-App
pnpm install
```

Environment variables for the API server:

| Variable | Purpose |
|---|---|
| `DATABASE_URL` | PostgreSQL connection string |
| `GEMINI_API_KEY` | Google Gemini API key |
| `SESSION_SECRET` | JWT signing secret (always set this) |
| `PORT` | Server port (default 8080) |

```bash
# push the database schema (from lib/db)
pnpm --filter @workspace/db run push

# start the API and the frontend (two terminals)
pnpm --filter @workspace/api-server run dev
pnpm --filter @workspace/student-buddy run dev
```

**Generated output files** are written under `output/`: `output/generated_files/` holds summaries, flashcards, topic quizzes and PDF quizzes; `output/saved_results/` holds graded quiz results. Files are named with a timestamp and random id and carry a `_meta` block (type, user id, topic, created time).

## Limitations

- This repository does not currently include the shared `lib/` workspace packages (`@workspace/db` schema, API client, generated types) that the API imports, so the project cannot be built from a fresh clone until that folder is added.
- If `SESSION_SECRET` is not set, the code falls back to a built-in development secret -- always set your own before deploying; the fallback should be removed for production use.
- The adaptive system is rule-based with fixed thresholds; it does not learn from data.
- Quiz and flashcard quality depends on the LLM; questions are not fact-checked.
- No automated tests are included.

## Author

**Sajal Raj**
- GitHub: [Sajal-10903](https://github.com/Sajal-10903)
- Portfolio: [sajalraj-portfolio.vercel.app](https://sajalraj-portfolio.vercel.app)
- LinkedIn: [linkedin.com/in/sajal-raj-456b31252](https://www.linkedin.com/in/sajal-raj-456b31252/)
