<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://ai.google.dev/static/site-assets/images/share-ais-513315318.png" />
</div>

# MAGIC CHAT

MAGIC CHAT is a private classroom application with Admin-created users, administrator management, realtime messaging, announcements, and SQLite persistence.

## Run locally

Prerequisites:

- Node.js 22.18 or newer
- npm (or Bun)

From this folder:

```powershell
npm install
npm run dev
```

Open `http://localhost:3000`.

The root URL shows the login page for users created by the Admin. Open `/admin/login` to access the Administrator login.

Existing Admin records are authenticated from the database. To use deployment-managed Admin credentials instead:

```powershell
$env:ADMIN_USERNAME = "your-private-admin-username"
$env:ADMIN_PASSWORD = "your-private-admin-password"
npm run dev
```

Public registration and administrator bootstrap are disabled. Only Admin-created users can sign in at the root URL.

## Production

```powershell
npm run build
npm run start
```

The production server serves the built frontend and API from the same origin.

For deployment:

- Set `DATABASE_PATH` to a writable persistent SQLite file path.
- Optionally set both `ADMIN_USERNAME` and `ADMIN_PASSWORD` in deployment secrets for environment-managed Admin login.
- Set `APP_URL` and/or `CORS_ORIGINS` when the frontend and API are hosted on different origins.
- Keep `NODE_ENV=production` when starting the app outside the provided start script.

## Vercel

The included `vercel.json` builds the frontend into `dist`, and `api/[...path].ts`
serves `/api/*` through the Express API.

Vercel serverless functions do not support the long-lived WebSocket server used
by the local Node process. The frontend automatically falls back to REST polling
for chat and admin updates when `/ws` is unavailable.

Set these environment variables in the Vercel project:

- `TURSO_DATABASE_URL` - your persistent Turso/libSQL database URL.
- `TURSO_AUTH_TOKEN` - your Turso database authentication token.
- `ADMIN_USERNAME` and `ADMIN_PASSWORD` for environment-managed Admin login.

Do not use only `DATABASE_PATH=/tmp/magic-chat.db` for production. Vercel
serverless filesystem storage is ephemeral. Configure Turso for persistent
users, passwords, messages, sessions, and Admin settings.

To migrate the existing local database to Turso:

```powershell
$env:TURSO_DATABASE_URL = "libsql://your-database.turso.io"
$env:TURSO_AUTH_TOKEN = "your-turso-auth-token"
npm run db:migrate
```
