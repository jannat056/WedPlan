# WedPlan

WedPlan is a full-stack, role-based wedding planning and service booking platform with separate frontend (`wedplan-client`) and backend (`wedplan-server`) applications.

## Roles and Features

- **Customer:** Browse, search, and filter wedding services, view details, send or cancel booking requests, and manage profile and dashboard.
- **Vendor:** Manage vendor profile and wedding services, accept or reject booking requests, upgrade via Stripe Checkout beyond the free-tier active service limit, and access vendor dashboard.
- **Admin:** Manage users, vendors, and customers (including block/unblock), review or manage services, monitor transactions, and access admin dashboard.

## Tech Stack

- **Frontend:** Next.js, TypeScript / JavaScript, UI and motion libraries
- **Backend:** Node.js, Express.js, REST APIs, role-based access control
- **Database:** MongoDB (Atlas)
- **Authentication, Payments & Media:** Better Auth (email/password and Google OAuth), Stripe Checkout, ImgBB

## Repository Structure

- `wedplan-client/` — Next.js frontend application
- `wedplan-server/` — Node.js / Express backend API (`config`, `controllers`, `middleware`, `models`, `routes`, `index.js`, `package.json`, `test.http`)

## Local Setup

### Backend (`wedplan-server`)
1. `cd wedplan-server`
2. `npm install`
3. Configure `.env` with required environment variables (`PORT`, `MONGODB_URI`, `CLIENT_URL`, auth/token secrets, and Stripe keys).
4. Start the server (`npm start` or check `scripts` in `package.json`).

### Frontend (`wedplan-client`)
1. `cd wedplan-client`
2. `npm install`
3. Configure `.env` with required client/API environment variables.
4. `npm run dev`

## Admin Access Note

Public sign-up creates `Customer` or `Vendor` accounts. To assign `Admin` privileges in MongoDB Atlas, update the target user document's `role` field to `"Admin"`.
