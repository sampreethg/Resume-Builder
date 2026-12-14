# SIET Resume Builder

A full-stack resume builder for Sri Shakthi Institute of Engineering and Technology students. It provides a guided, four-page editing experience and exports a polished resume as a PDF.

## Features

- Student intake gate with student-keyed draft isolation
- Guided multi-section resume editor
- Live resume preview
- Education, internship, project, certification, publication, workshop, achievement, language, and reference sections
- GitHub repository autofill for project entries
- Passport photograph upload and validation
- Four preset resume themes plus a custom accent color
- Automatic draft saving in browser storage
- Supabase-backed, authenticated draft persistence
- Row-Level Security for user-isolated resume records
- PDF download with a browser print fallback
- AI-assisted summary and skills workflow

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 16, React 19, TypeScript, Tailwind CSS |
| Backend | Node.js, Express, TypeScript |
| Database and authentication | Supabase |
| PDF export | html2pdf.js |
| Icons | Lucide React |

## Project Structure

```text
.
├── src/                 # Next.js frontend application
├── frontend/            # Frontend deployment copy
├── backend/             # Express API
├── database/            # Supabase migration and RLS scripts
├── public/              # Static assets
├── DEPLOYMENT.md        # Vercel, Render, and Supabase deployment guide
└── package.json         # Frontend dependencies and scripts
```

## Local Development

### Prerequisites

- Node.js 20 or later
- npm
- A Supabase project

### 1. Configure the frontend

```bash
npm install
```

Create `.env.local` in the repository root and set:

```dotenv
NEXT_PUBLIC_SUPABASE_URL=https://<project-ref>.supabase.co
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=<publishable-key>
NEXT_PUBLIC_BACKEND_API_URL=http://localhost:5000
```

Start the frontend:

```bash
npm run dev
```

Open `http://localhost:3000`.

### 2. Configure Supabase

Run [`database/supabase_migration_resumes.sql`](database/supabase_migration_resumes.sql) in the Supabase SQL Editor to create the `resumes` table and policies.

### 3. Run the backend

```bash
cd backend
npm install
```

Create `backend/.env` and set:

```dotenv
PORT=5000
NODE_ENV=development
SUPABASE_URL=https://<project-ref>.supabase.co
SUPABASE_SECRET_KEY=<secret-key>
SUPABASE_JWKS_URL=https://<project-ref>.supabase.co/auth/v1/.well-known/jwks.json
FRONTEND_URL=http://localhost:3000
```

Start the API:

```bash
npm run dev
```

The health endpoint is available at `http://localhost:5000/api/health`.

## Available Scripts

Run these from the repository root:

| Command | Description |
|---|---|
| `npm run dev` | Start the Next.js development server |
| `npm run build` | Create a production frontend build |
| `npm run start` | Start the production frontend server |
| `npm run lint` | Run ESLint |

Run `npm run dev`, `npm run build`, or `npm start` inside `backend/` for the corresponding API commands.

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/health` | Report backend health |
| `GET` | `/api/resumes` | Load the authenticated user's resume |
| `POST` | `/api/resumes` | Create or update the authenticated user's resume |

Resume endpoints require a valid Supabase bearer token.

## Deployment

Detailed deployment instructions are available in [`DEPLOYMENT.md`](DEPLOYMENT.md).

The application is designed for:

- **Frontend:** Vercel
- **Backend:** Render
- **Database and authentication:** Supabase

## Security

- Browser drafts are isolated by a student-specific local-storage key.
- Supabase Row-Level Security is applied to resume records.
- Backend resume operations validate the incoming Supabase JWT.
- Secret and service credentials must remain server-side and must never be added to `NEXT_PUBLIC_*` variables.
