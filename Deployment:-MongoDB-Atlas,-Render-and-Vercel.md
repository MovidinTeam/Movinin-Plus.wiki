# Deployment Architecture: MongoDB Atlas, Render and Vercel

---

This page describes how Movinin-Plus is deployed in production: the database, the backend, and the two frontends (admin and users).

## Overview

The project is deployed across three independent services that communicate with each other using environment variables:

| Component | Service | Content |
|---|---|---|
| Database | MongoDB Atlas | Application collections (users, bookings, properties, locations, etc.) |
| Backend (API) | Render | `backend/` folder from the repository |
| Admin Frontend | Vercel | `admin/` folder from the repository |
| Users Frontend | Vercel | `frontend/` folder from the repository |

```text
MongoDB Atlas  <──  Backend (Render)  <──  Admin (Vercel)
                                      <──  Users Frontend (Vercel)
```

## 1. Database: MongoDB Atlas

The database is hosted on a MongoDB Atlas cluster. The backend connects using **Mongoose** via a connection string (`MI_DB_URI`) provided by Atlas when creating the project/cluster, configured as an environment variable in Render (never in the source code).

### Automatic creation of collections and indexes

Collections **are not created manually** in Atlas. The backend generates them automatically upon startup, in `backend/src/utils/databaseHelper.ts`:

*   When starting the server (`index.ts`), `databaseHelper.connect()` is executed to open the connection with Mongoose.
*   Immediately after, `databaseHelper.initialize()` iterates through the application models (`Booking`, `Country`, `Location`, `LocationValue`, `Notification`, `Property`, `PushToken`, `Token`, `User`, etc.) and for each one:
    *   Creates the collection if it does not exist.
    *   Creates its indexes (`createIndexes()`).
    *   Creates text (search) indexes on `Property.name` and `LocationValue.value`.
    *   Creates/updates TTL (Time-To-Live) indexes for `Booking`, `User` and `Token`.

This explains why the database schema appears "on its own": it is a programmatic initialization step, not a manual configuration in the Atlas dashboard.

### Relevant environment variables (backend)

| Variable | Purpose |
|---|---|
| `MI_DB_URI` | MongoDB Atlas connection string |
| `MI_DB_SSL` | Enables/disables TLS in the connection |
| `MI_DB_DEBUG` | Activates Mongoose logs (queries) |

> The actual values (user, password, cluster host) are managed solely as environment variables in Render and are not versioned in the repository.

## 2. Backend: Render

The backend (`backend/` folder) is deployed as a Web Service on Render, connected directly to the GitHub repository (`MovidinTeam/Movinin-Plus`) using that folder as the *root directory*.

### Deployment commands

The backend's `package.json` includes scripts specifically designed for this workflow:

*   **Build command:** `npm run build` — compiles TypeScript (`tsc --build`) and transpiles with Babel.
*   **Start command:** `npm run start:render` — runs the already compiled code directly (`dist/src`), without recompiling on every startup.

With every push to the repository, Render automatically rebuilds and redeploys the backend.

### Relevant environment variables (backend)

Configured in the Render dashboard, among the main ones:

*   Database connection: `MI_DB_URI`, `MI_DB_SSL`
*   Authentication / cookies: `MI_COOKIE_SECRET`, `MI_JWT_SECRET`, `MI_AUTH_COOKIE_DOMAIN`
*   Allowed hosts (CORS/cross-domain cookies): `MI_ADMIN_HOST`, `MI_FRONTEND_HOST`
*   Port: `MI_PORT`
*   Integrations (email, payments, OAuth, etc. as enabled in the project)

The `MI_ADMIN_HOST` and `MI_FRONTEND_HOST` variables are important because the backend validates the origin of the session cookies arriving from the Vercel frontends against them.

## 3. Frontends: Vercel (Admin and Users)

Each frontend is an independent Vite-based application, with its own project on Vercel:

| Vercel Project | Repo Folder | Audience |
|---|---|---|
| Admin | `admin/` | Administration panel |
| Frontend | `frontend/` | End-user site |

Both use `vercel.json` solely to redirect all routes to `index.html` (necessary in SPA applications with client-side routing).

### Key environment variable

The variable that connects each frontend with the backend deployed on Render is:

```env
VITE_MI_API_HOST=https://<your-render-backend-url>
```

Without this variable configured in Vercel, the corresponding frontend does not know which API to call. The remaining variables (`VITE_MI_PAGE_SIZE`, `VITE_MI_CURRENCY`, reCAPTCHA/Stripe/PayPal public keys, etc.) control interface behavior, not the connection itself.

## Summary deployment flow

1.  Create the cluster/project in MongoDB Atlas and get the connection string.
2.  Create the Web Service in Render, pointing to the `backend/` folder of the GitHub repository, with `MI_DB_URI` and other variables configured.
3.  Render builds and runs the backend; upon startup, the backend itself creates the collections and indexes in Atlas.
4.  Create two projects in Vercel (`admin/` and `frontend/`), each with `VITE_MI_API_HOST` pointing to the public URL of the backend on Render.
5.  Each push to GitHub automatically triggers redeployment on Render and Vercel.