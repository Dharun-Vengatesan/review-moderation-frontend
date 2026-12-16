# Review Moderation Platform — Frontend (FSD-04)

Standalone React + Vite frontend for the **Review Moderation Platform**.

---

## Features

- **Login & Registration Pages**: Authenticates `USER` and `MODERATOR` accounts via JWT.
- **Role-Based Protected Routes**: Enforces role-based views using `ProtectedRoute` (`/user` for `USER`, `/moderator` for `MODERATOR`).
- **User Dashboard**: Submit reviews (with backend duplicate-item error handling) and view live moderation statuses (`PENDING`, `APPROVED`, `REJECTED`).
- **Moderator Dashboard**: Filter all submitted reviews and approve/reject with optional moderation notes.
- **SPA Routing Ready**: Includes `vercel.json` and `public/_redirects` for direct route reloads on Vercel and Netlify.

---

## Tech Stack

- React 18, Vite 6
- React Router DOM 7
- Axios

---

## Running Locally

### 1. Configure Environment Variables

```bash
cp .env.example .env
```

Set `VITE_API_BASE_URL` to your backend `/api` URL (defaults to `http://localhost:5000/api`).

### 2. Install & Run

```bash
npm install
npm run dev
```

### 3. Production Build

```bash
npm run build
```

---

## Deploying (Vercel / Netlify)

1. Connect this repository (`https://github.com/Dharun-Vengatesan/review-moderation-frontend`).
2. Set build command to `npm run build` and output directory to `dist`.
3. Add environment variable `VITE_API_BASE_URL=https://<your-live-backend-url>/api`.
4. Ensure your backend `CORS_ORIGIN` includes your deployed frontend URL.
