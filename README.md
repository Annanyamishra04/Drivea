# Drivea: Cloud Storage Platform

A full stack cloud storage app inspired by Google Drive and Dropbox. Users can sign up, upload files, organize them into folders, share them with links, and restore or permanently delete items from Trash.

> Note: the backend runs on a free tier and sleeps when idle, so the first request after a break can take up to a minute.

## Features

- User signup and login with JWT authentication
- Create folders and organize files
- Upload multiple files with a storage quota per user (1 GB by default)
- File preview and download
- Rename and move files and folders
- Search and sort (name, date, size)
- Trash with restore and permanent delete
- Share files and folders using shareable links, with optional expiry
- Responsive UI

## Tech Stack

**Frontend:** React, Vite, Tailwind CSS, React Router, Axios, Lucide icons, React Hot Toast

**Backend:** Node.js, Express.js, JWT, bcryptjs, Multer

**Database and storage:** Neon Postgres, Neon Object Storage (S3 compatible)

**Deployment:** Vercel (frontend), Render (backend)

## Project Structure

```
Drivea/
  backend/
    config/         database and storage setup
    controllers/    auth, files, folders, trash, shares
    middleware/     auth and upload
    routes/
    services/
    utils/
    server.js
  frontend/
    src/
      components/   files, folders, layout, ui
      context/      app state (AppContext)
      hooks/        useDrive
      pages/        Login, Drive, Trash, shared pages
      configs/      axios instance
```

## Getting Started

### Prerequisites

- Node.js 18 or newer
- A Neon account (Postgres database and Object Storage)

### 1. Clone the repo

```bash
git clone https://github.com/Annanyamishra04/Drivea.git
cd Drivea
```

### 2. Backend setup

```bash
cd backend
npm install
```

Create `backend/.env` (see `backend/.env.example` for the full list of keys):

```
DATABASE_URL=
JWT_SECRET=
ORIGINS=http://localhost:5173
PORT=3000
NODE_ENV=development
MAX_STORAGE_PER_USER=1073741824
```

Start the server:

```bash
npm run dev
```

The server creates the required tables on startup.

### 3. Frontend setup

```bash
cd frontend
npm install
```

Create `frontend/.env`:

```
VITE_API_URL=http://localhost:3000
```

Start the app:

```bash
npm run dev
```

Open http://localhost:5173.

## Deployment

**Backend (Render)**

- Root directory: `backend`
- Build command: `npm install`
- Start command: `npm start`
- Add all backend environment variables. Set `NODE_ENV=production` and set `ORIGINS` to your frontend URL (no trailing slash).

**Frontend (Vercel)**

- Root directory: `frontend`
- Environment variable: `VITE_API_URL` set to your Render backend URL (no trailing slash)
- `frontend/vercel.json` rewrites all routes to `index.html` so React Router works on refresh.

Because the frontend and backend are on different domains, the app sends the JWT in the `Authorization: Bearer` header (stored in `localStorage`) as well as in a cookie.

## API Overview

| Area | Base route |
| --- | --- |
| Auth | `/api/auth` |
| Folders | `/api/folders` |
| Files | `/api/files` |
| Trash | `/api/trash` |
| Shares | `/api/shares` |

## Author

Built by [Annanya Mishra](https://github.com/Annanyamishra04)
