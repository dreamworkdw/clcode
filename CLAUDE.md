# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

GPU supplier information collection system (GPU供应商信息采集系统). A full-stack web app where GPU server suppliers fill out a multi-step form, and an admin reviews submissions via a dashboard.

## Development Commands

```bash
# Install dependencies and start server
cd server && npm install && npm start
# Server runs on http://localhost:3000
```

Docker deployment:
```bash
# Basic (app only)
docker-compose up -d

# With Nginx reverse proxy + HTTPS support
docker-compose --profile with-nginx up -d

# Interactive deployment script
bash deploy.sh
```

There is no test suite and no lint configuration.

## Architecture

**Single-server Express app** — `server/app.js` serves both static files (from `public/`) and JSON APIs. All backend logic lives in that one file (~625 lines).

**Frontend**: Three self-contained HTML files at the repo root (not in `public/`), each with embedded CSS and JavaScript:
- `index.html` — GPU calculator / landing page
- `supplier-form.html` — Multi-step supplier data collection form
- `admin.html` — Admin dashboard with statistics, filtering, pagination, CSV export

**Backend** (`server/app.js`):
- Express with Helmet (security headers), CORS, express-rate-limit
- SQLite via `better-sqlite3` (synchronous driver), WAL mode enabled
- Multer handles file uploads; files stored under `uploads/YYYYMMDD/`
- In-memory session token store (24-hour expiry; tokens lost on restart)

**Database** (SQLite at `/app/data/submissions.db`):
- `submissions` — core supplier data stored as JSON blob plus indexed columns (supplier_name, gpu_models, city, submit_time)
- `files` — uploaded files linked to submissions
- `admin_users` — single admin account; password hashed with SHA-256

## API

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/api/health` | — | Health check |
| POST | `/api/upload` | — | File upload (rate-limited) |
| POST | `/api/submissions` | — | Submit supplier form (rate-limited: 20/hr) |
| POST | `/api/admin/login` | — | Login → returns Bearer token |
| GET | `/api/admin/submissions` | Bearer | List with filtering & pagination |
| GET | `/api/admin/submissions/:id` | Bearer | Single submission detail |
| GET | `/api/admin/stats` | Bearer | Dashboard statistics |
| GET | `/api/admin/export/csv` | Bearer | Full CSV export |
| DELETE | `/api/admin/submissions/:id` | Bearer | Delete submission |
| POST | `/api/admin/change-password` | Bearer | Update password |

Default admin credentials: `admin` / `admin123`

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `PORT` | `3000` | Server port |
| `NODE_ENV` | — | Set to `production` in Docker |
| `ALLOWED_ORIGINS` | `*` | Comma-separated CORS origins |

## Key Implementation Notes

- **Rate limiting**: 100 req/15 min globally; 20 submissions/hr per IP
- **File uploads**: Whitelist of MIME types (PDF, Excel, Word, images); 20 MB limit
- **CSV export** loads all rows into memory — can be slow for large datasets
- Session tokens are stored in-memory; a server restart invalidates all admin sessions
- The `public/` directory exists but the main HTML files (`index.html`, `supplier-form.html`, `admin.html`) are served from the repo root, not from `public/`
