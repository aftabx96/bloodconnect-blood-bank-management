# BloodConnect — Blood Bank Management System

A blood-bank management system built as a **Database Systems** course project.
It exposes a REST API backed by **PostgreSQL** and a single-page dashboard for
managing donors, hospitals, blood inventory, donations, and blood requests.

## Tech stack

- **Backend:** Node.js, Express 5, [`pg`](https://node-postgres.com/) (PostgreSQL driver)
- **Database:** PostgreSQL (developed against a [Neon](https://neon.tech) cloud instance)
- **Frontend:** Static HTML + Tailwind CSS (CDN) + Chart.js dashboard
- **Config:** `dotenv`

## Project structure

```
.
├── backend/            # Express REST API
│   ├── app.js          # App entry point + route wiring
│   ├── db/pool.js      # PostgreSQL connection pool (reads DATABASE_URL)
│   ├── routes/         # Route modules (users, hospitals, inventory, ...)
│   └── package.json
├── frontend/
│   └── index.html      # Dashboard UI
└── docs/               # Project report & presentation
```

## API modules

`users`, `admins`, `hospitals`, `blood_inventory`, `blood_requests`,
`bloodTypes`, `donations`, `eligibility`, `locations`, `notifications`.

## Getting started

### Prerequisites
- Node.js 18+
- A PostgreSQL database (local, or a free Neon instance)

### Setup

```bash
cd backend
npm install

# Create your environment file from the template
cp .env.example .env
# then edit .env and set DATABASE_URL to your own database
```

`.env`:
```
DATABASE_URL='postgresql://USER:PASSWORD@HOST/DBNAME?sslmode=require'
PORT=3000
```

### Run

```bash
node app.js
```

The API starts on `http://localhost:3000` (`GET /` returns
`BloodConnect API is working`). Open `frontend/index.html` in a browser to use
the dashboard.

## Notes

- **Secrets are not committed.** The real `.env` is git-ignored; use
  `.env.example` as a template and supply your own database credentials.
- The original database schema lives in the project report under `docs/`.
