# FSD-17: Approval Workflow Management System (Aprovo Hub Backend)

Backend REST API for the **Approval Workflow Management System** (Project Code: FSD-17), built with Node.js, Express.js, MongoDB Atlas, Mongoose, JWT authentication (HTTP-only cookies + Bearer tokens), token revocation, and bcrypt password hashing.

## Features
- Role-based **approval workflow** supporting `CREATOR` and `APPROVER` roles
- Submit, view, approve, and reject **approval** requests
- Critical workflow rule: Creators cannot approve or reject their own requests
- Secure JWT authentication with `cookie-parser` and revoked-token blacklisting

## API Endpoints
- `POST /api/auth/register` — Register user (minimum 6-character password)
- `POST /api/auth/login` — Login user and issue JWT cookie/token
- `POST /api/auth/logout` — Logout and revoke JWT token
- `POST /api/requests` — Create a new approval workflow request (`CREATOR`)
- `GET /api/requests` — Get approval workflow requests
- `PUT /api/requests/:id/status` — Approve or reject a request (`APPROVER`)