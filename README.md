# SIET Institutional Resume Builder

> An institutional 4-page A4 resume dossier generator built for students of **Sri Shakthi Institute of Engineering and Technology (SIET)**, featuring a multi-step editor, real-time print preview, customizable themes, high-resolution PDF export, and an RLS-isolated Supabase backend.

[![Next.js](https://img.shields.io/badge/Next.js-16.4-000000?logo=next.js&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19.3-61DAFB?logo=react&logoColor=000000)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4.x-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Express](https://img.shields.io/badge/Express-4.21-000000?logo=express&logoColor=white)](https://expressjs.com/)
[![Supabase](https://img.shields.io/badge/Supabase-RLS_%26_JWKS-3FCF8E?logo=supabase&logoColor=white)](https://supabase.com/)
[![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Repository Structure](#repository-structure)
- [Quick Start with Docker (Recommended)](#quick-start-with-docker-recommended)
- [Local Development Setup](#local-development-setup)
- [Environment Variables](#environment-variables)
- [API Reference](#api-reference)
- [Security Model](#security-model)
- [Deployment](#deployment)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

The **SIET Institutional Resume Builder** streamlines placement-ready resume creation by converting structured student input into a standardized, publication-quality **4-page A4 dossier**. It pairs a responsive Next.js frontend with an Express + TypeScript backend enforcing strict **Row-Level Security (RLS)** and cryptographic **JWKS token verification** via Supabase.

---

## Key Features

- **Institutional 4-Page A4 Dossier**: Standardized layout covering personal details, passport photo frame (3:4), professional objective, academic credentials, technical skills, projects, and co-curricular achievements.
- **Multi-Step Form Builder**: Guided, structured entry with support for manual/custom degrees and batch durations.
- **Live A4 Preview**: Real-time synchronized preview reflecting edits and theme changes instantaneously.
- **Direct PDF Export**: High-DPI client-side PDF generation via `html2pdf.js` (`html2canvas` + `jsPDF`) with automatic page breaks and native browser print fallback.
- **Theme Accent Customization**: Institutional presets (Classic Black, Executive Navy, Slate Steel, Forest Spruce) plus custom hex color selection.
- **AI Summary Assistant**: Built-in modal helper for drafting tailored professional objective statements.
- **Student Intake Gate & Draft Persistence**: Session-gated workflow with per-student draft isolation and reload-safe auto-save gating.
- **Zero-Leakage Backend Security**: Standalone Express API using `@supabase/server` with JWKS verification and RLS policies (`auth.uid() = user_id`).

---

## Architecture

```mermaid
flowchart LR
    U[Student Browser] --> FE[Next.js Frontend :3000]
    FE -->|PDF Export| PDF[html2pdf.js / Print]
    FE -->|Bearer JWT| BE[Express API :5000]
    BE -->|JWKS Verify| AUTH[Supabase Auth JWKS]
    BE -->|RLS-Scoped Client| DB[(Supabase PostgreSQL)]
```

---

## Tech Stack

| Layer | Technology |
| --- | --- |
| **Frontend** | Next.js 16.4 (App Router, Turbopack), React 19, TypeScript 5, Tailwind CSS 4 |
| **UI & Icons** | `lucide-react` |
| **PDF Engine** | `html2pdf.js` (`html2canvas` + `jsPDF`) + CSS `@media print` |
| **Backend** | Node.js 22, Express 4, TypeScript 5, `tsx`, `@supabase/server` |
| **Database & Auth** | Supabase (PostgreSQL, Row-Level Security, JWKS JWT verification) |
| **Containerization** | Docker (multi-stage Alpine images) & Docker Compose |

---

## Repository Structure

```text
Resume-Builder/
├── frontend/                  # Next.js 16 frontend application
│   ├── src/
│   │   ├── app/               # App Router pages & layout
│   │   ├── components/        # MultiStepForm, ResumePreview, ThemeSelector, AISummaryModal, StudentIntakeGate
│   │   ├── constants/         # Institutional college & course metadata
│   │   ├── types/             # TypeScript interfaces for ResumeData
│   │   └── utils/             # Security & draft-key helpers
│   ├── Dockerfile
│   ├── .dockerignore
│   └── .env.example
├── backend/                   # Express + TypeScript API server
│   ├── src/
│   │   ├── index.ts           # REST endpoints & CORS/health check
│   │   └── lib/
│   │       └── supabaseServer.ts  # JWKS verification & RLS-scoped client
│   ├── Dockerfile
│   ├── .dockerignore
│   └── .env.example
├── database/                  # PostgreSQL / Supabase SQL schema & RLS rules
│   ├── supabase_migration_resumes.sql
│   └── supabase_rls_security_rules.sql
├── docker-compose.yml         # Full-stack Docker orchestration
├── DEPLOYMENT.md              # Vercel + Render + Supabase deployment guide
├── LICENSE                    # MIT License
└── README.md
```

---

## Quick Start with Docker (Recommended)

Run the entire stack on **any OS** (Windows, macOS, Linux) with [Docker](https://www.docker.com/) installed.

### 1. Clone the Repository

```bash
git clone https://github.com/sampreethg/Resume-Builder.git
cd Resume-Builder
```

### 2. Configure Environment Variables (Optional for UI-only testing)

Create a `.env` file in the repository root if you are connecting to a live Supabase project:

```env
# Backend
SUPABASE_URL=https://<your-project>.supabase.co
SUPABASE_SECRET_KEY=<your-secret-key>
SUPABASE_JWKS_URL=https://<your-project>.supabase.co/auth/v1/.well-known/jwks.json
FRONTEND_URL=http://localhost:3000

# Frontend (build-time)
NEXT_PUBLIC_SUPABASE_URL=https://<your-project>.supabase.co
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=<your-publishable-key>
NEXT_PUBLIC_BACKEND_API_URL=http://localhost:5000
```

### 3. Build & Start Both Services

```bash
docker compose up --build
```

- **Frontend**: [http://localhost:3000](http://localhost:3000)
- **Backend API**: [http://localhost:5000](http://localhost:5000)
- **Health Check**: [http://localhost:5000/api/health](http://localhost:5000/api/health)

To stop and clean up containers:

```bash
docker compose down
```

To run in detached (background) mode:

```bash
docker compose up -d --build
```

---

## Local Development Setup

### Prerequisites

- **Node.js** `>= 20.x` (Node 22 LTS recommended)
- **npm** `>= 10.x`
- A **Supabase** project (optional for local form & PDF testing)

### 1. Database Setup (Supabase)

1. Open your project's **SQL Editor** in the Supabase Dashboard.
2. Execute `database/supabase_migration_resumes.sql` to create the `public.resumes` table and enable RLS.
3. Verify the policies in `database/supabase_rls_security_rules.sql`.

### 2. Backend Setup

```bash
cd backend
cp .env.example .env    # Fill in your Supabase credentials
npm install
npm run dev
```

The API server starts on `http://localhost:5000`.

### 3. Frontend Setup

In a separate terminal:

```bash
cd frontend
cp .env.example .env.local    # Fill in your public Supabase & backend URLs
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## Environment Variables

### Backend (`backend/.env`)

| Variable | Required | Default | Description |
| --- | --- | --- | --- |
| `NODE_ENV` | No | `production` | Runtime environment |
| `PORT` | No | `5000` | HTTP server port |
| `SUPABASE_URL` | Yes* | — | Supabase project URL |
| `SUPABASE_SECRET_KEY` | Yes* | — | Server-only secret key (**never** expose to frontend) |
| `SUPABASE_JWKS_URL` | Yes* | — | JWKS endpoint for JWT signature verification |
| `FRONTEND_URL` | No | `http://localhost:3000` | Allowed CORS origin(s), comma-separated |

### Frontend (`frontend/.env.local`)

| Variable | Required | Default | Description |
| --- | --- | --- | --- |
| `NEXT_PUBLIC_SUPABASE_URL` | Yes* | — | Public Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | Yes* | — | Public publishable/anon key |
| `NEXT_PUBLIC_BACKEND_API_URL` | No | `http://localhost:5000` | Backend API base URL |

*\*Required only when using authenticated cloud persistence via Supabase.*

---

## API Reference

| Method | Endpoint | Auth | Description |
| --- | --- | --- | --- |
| `GET` | `/api/health` | Public | Returns service health, uptime, and timestamp |
| `GET` | `/api/resumes` | Bearer JWT | Fetches the authenticated student's resume draft (RLS-isolated) |
| `POST` | `/api/resumes` | Bearer JWT | Creates or updates the authenticated student's resume draft |

Example health check:

```bash
curl http://localhost:5000/api/health
```

---

## Security Model

- **Row-Level Security (RLS)**: Every `SELECT`, `INSERT`, `UPDATE`, and `DELETE` on `public.resumes` is restricted by `auth.uid() = user_id`.
- **Server-Side Isolation**: Secret keys live exclusively in the backend runtime and are never bundled into the browser client.
- **Container Hardening**: Both Dockerfiles use multi-stage Alpine builds, run under dedicated non-root users (`nextjs` / `expressjs`), and include native `HEALTHCHECK` probes.
- **Secret Hygiene**: `.gitignore` and `.dockerignore` exclude all `.env*` files from commits and build contexts.

---

## Deployment

For production cloud hosting across **Vercel (Frontend)**, **Render (Backend)**, and **Supabase (Database)**, follow the step-by-step instructions in [`DEPLOYMENT.md`](./DEPLOYMENT.md).

---

## Contributing

Contributions, bug reports, and feature requests are welcome!

1. Fork the repository.
2. Create a feature branch: `git checkout -b feat/your-feature`.
3. Commit your changes with a clear message.
4. Push to your fork and open a Pull Request.

---

## License

This project is licensed under the **MIT License** — see the [`LICENSE`](./LICENSE) file for details.
