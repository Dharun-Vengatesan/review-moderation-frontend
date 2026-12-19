# Review Moderation Platform — Frontend (FSD-04)

Standalone React + Vite frontend for the **Review Moderation Platform**, featuring JWT authentication, role-based dashboards (`USER` and `MODERATOR`), duplicate-submission error feedback, and dynamic database-backed status updates.

---

## Live Deployment Links

- **Live Frontend URL (Vercel)**: https://review-moderation-frontend-phi.vercel.app
- **Live Backend URL (Render)**: https://review-moderation-backend-85pr.onrender.com
- **Backend GitHub Repo**: https://github.com/Dharun-Vengatesan/review-moderation-backend

---

## Tech Stack Used

- React 18, Vite 6
- React Router DOM 7 (`BrowserRouter` + `ProtectedRoute`)
- Axios (JWT `Authorization: Bearer <token>` interceptor)
- Deployed on Vercel (`vercel.json` + `public/_redirects` for SPA routing)

---

## User Roles and Permissions

| View / Action | `USER` | `MODERATOR` |
| --- | :---: | :---: |
| `/register` & `/login` | Yes | `/login` only |
| `/user` (`UserDashboard`) — Submit review & track own statuses | Yes | Redirected to `/moderator` |
| `/moderator` (`ModeratorDashboard`) — Filter all reviews & Approve/Reject | Redirected to `/user` | Yes |

### Demo Moderator Credentials
- **Email**: `moderator@reviewplatform.com`
- **Password**: `Moderator@123`

---

## Backend API Endpoints Consumed

- `POST /api/auth/register` — Register `USER`
- `POST /api/auth/login` — Authenticate `USER` or `MODERATOR`
- `POST /api/auth/forgot-password` — Request single-use password reset token
- `POST /api/auth/reset-password` — Reset password using reset token
- `GET /api/auth/me` — Verify active JWT session
- `POST /api/reviews` — Submit review (`409` on duplicate item)
- `GET /api/reviews/my` — Fetch logged-in user's reviews & statuses
- `GET /api/moderator/reviews` — Fetch all reviews across users
- `PATCH /api/moderator/reviews/:id` — Approve or reject a review

---

## Steps to Run Locally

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

Open `http://localhost:5173`.

### 3. Production Build

```bash
npm run build
```
