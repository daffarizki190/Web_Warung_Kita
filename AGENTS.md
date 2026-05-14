## Cursor Cloud specific instructions

This is **Warung Daffa** — a Point-of-Sale (POS) and shop management system for an Indonesian warung (small grocery store). It has a React 19 frontend (Vite) and an Express 5 backend.

### Architecture

| Component | Path | Port | Command |
|-----------|------|------|---------|
| React Frontend | `/` (root) | 5174 | `npm run dev` |
| Express Backend | `/server` | 5000 | `npm run dev` |

### Key notes

- **No PostgreSQL needed**: The backend uses `pg-mem` (in-memory DB) as an automatic fallback when PostgreSQL is unavailable. All features work without a real database.
- **Two separate `npm install`**: Root for the frontend, `server/` for the backend. Both must be installed independently.
- **Seeded users**: `admin`/`password123` (admin role), `Mamah`/`mamah123`, `Bapak`/`bapak123`, `Diva`/`diva123`, `Daffa`/`daffa123`, `Faris`/`faris123` (cashier role). Note: with pg-mem fallback, the `admin` password may occasionally fail bcrypt compare — use a cashier account as a reliable alternative.
- **Lint**: `npm run lint` (runs ESLint on frontend code; server/ is excluded via `eslint.config.js`).
- **Build**: `npm run build` (Vite production build to `dist/`).
- **No automated tests**: `server/package.json` has a placeholder test script only.
- The `/pos-app` directory is an unused Vite boilerplate scaffold — ignore it.
- The frontend proxies nothing; it calls `http://localhost:5000` directly (configured in `src/context/store.js` or via `VITE_API_URL`).
