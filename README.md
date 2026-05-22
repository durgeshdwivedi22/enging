# CareerOS – AI Powered Student Career Operating System

A futuristic MERN career management platform for engineering students.

## Overview

CareerOS provides:
- premium SaaS-style dashboard
- study planning and daily routine tools
- placement and company tracking
- AI-powered career suggestions
- habit tracking, analytics, and resume support

## Tech stack

- Frontend: React, Vite, Tailwind CSS, Framer Motion, React Router DOM, Zustand, Recharts, Axios
- Backend: Node.js, Express, MongoDB, Mongoose, JWT auth

## Installation

### 1. Configure environment

Create `.env` files from the examples:

- `server/.env.example` → `server/.env`
- `client/.env.example` → `client/.env`

### 2. Install dependencies

```bash
cd server
npm install

cd ../client
npm install
```

### 3. Run locally

```bash
cd server
npm run dev

cd ../client
npm run dev
```

Open the frontend at `http://localhost:5173`.

## Deployment

### Frontend

- Deploy `client` to Vercel
- Use `npm run build`
- Configure `VITE_API_URL` to point at the deployed backend URL

### Backend

- Deploy `server` to Railway or Render
- Use `npm run start`
- Configure environment variables `MONGODB_URI`, `JWT_SECRET`, `CLIENT_URL`

## API

The backend exposes `/api/auth`, `/api/tasks`, `/api/companies`, `/api/materials`, `/api/habits`, `/api/analytics`, `/api/goals`, `/api/ internships`, `/api/resumes`.

## Notes

- Authentication uses JWT token cookies and authorization headers.
- UI is built to feel futuristic with glassmorphism, motion, charts, and responsive dashboard design.
"# enging" 
