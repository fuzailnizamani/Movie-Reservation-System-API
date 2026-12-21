Here's the README in clean markdown — copy the whole block below and paste it into your `README.md` file:

```markdown
# Movie Reservation System

A full-stack movie ticket booking app. Users can browse movies, pick showtimes, choose seats, pay with Stripe, and manage their reservations. Admins can manage movies, screens, seats, showtimes, pricing, and view reservation reports.

I built this to understand how real booking systems handle **seat locking**, **payment holds**, and **webhook-driven confirmation** — the parts that are easy to fake and hard to get right.

**Live demo:** https://movie-reservation-system-api.vercel.app/
**Stack:** React + Vite · Node.js + Express · PostgreSQL · Stripe
**GitHub:** https://github.com/fuzailnizamani

---

## Table of Contents

- [What it does](#what-it-does)
- [How it works](#how-it-works)
- [Tech stack](#tech-stack)
- [Database](#database)
- [API overview](#api-overview)
- [Running locally](#running-locally)
- [Environment variables](#environment-variables)
- [Security](#security)
- [Testing](#testing)
- [Known limitations](#known-limitations)
- [If I had more time](#if-i-had-more-time)
- [About](#about)

---

## What it does

### For customers
- Register / login with JWT access + refresh tokens
- Browse and filter movies by title or genre
- View showtimes and live seat availability per screening
- Select multiple seats with per-seat pricing (category surcharges + showtime overrides)
- Create a reservation with a **10-minute payment hold**
- Pay via Stripe Payment Intents + Stripe Elements
- View reservations, cancel eligible ones, and download PDF receipts

### For admins (`/admin`, role-protected on client and server)
- Create, update, archive movies and screens
- Generate seats and configure seat categories + surcharges
- Create showtimes with overlap prevention on the same screen
- Set showtime base prices and per-seat price overrides
- View paginated reservation reports with status / movie / date filters
- Business rules that preserve booking history (e.g. can't archive a screen with upcoming showtimes)

---

## How it works

The important part is the **reservation flow**, because that's where the real logic lives:

1. **Seat selection** — client shows inventory, but never decides the final price.
2. **Reservation creation** — inside a PostgreSQL transaction, the server:
   - locks the showtime and selected seat rows,
   - rechecks availability,
   - recalculates each seat as `price_override_cents ?? base_price_cents + surcharge_cents`,
   - creates a `pending_payment` reservation,
   - marks the seats `pending_payment`.
3. **Payment** — server creates/reuses a Stripe PaymentIntent for the **server-calculated** amount.
4. **Confirmation** — Stripe sends a signed `payment_intent.succeeded` webhook. The server verifies signature, metadata, amount, and currency before confirming the reservation and marking seats `booked`.
5. **Expiration** — a `node-cron` worker runs every minute and expires `pending_payment` reservations older than 10 minutes, releasing their seats.
6. **Edge case** — if Stripe reports a successful payment *after* the reservation expired, the webhook doesn't confirm it; it triggers an idempotent refund instead.

The webhook route is registered **before** `express.json()` so Stripe receives the raw body needed for signature verification. That detail matters and it's easy to get wrong.

---

## Tech stack

**Frontend:** React 18, Vite, React Router, Axios (with token refresh), React Hook Form + Zod, Stripe Elements, Lucide icons, date-fns

**Backend:** Node.js, Express 5, CommonJS, pg (connection pooling + transactions), node-cron, PDFKit, dotenv

**Database:** PostgreSQL with `node-pg-migrate` migrations

**Auth:** JWT access (1h) + refresh (7d), bcrypt, user + admin middleware

**Payments:** Stripe Payment Intents, Elements, signed webhooks (payment success / failure / refund updates)

---

## Database

Main tables: `users`, `movies`, `screens`, `seats`, `showtimes`, `showtime_seats` (per-screening inventory), `reservations`, `reservation_seats` (price/label snapshot).

A few things I was deliberate about:
- `reservation_seats` stores a **snapshot** of what was booked, so later seat changes don't rewrite history.
- `showtime_seats` uses a **composite primary key** so a seat can only exist once per showtime.
- Seat availability during booking is protected by **PostgreSQL transactions + row locks**, not just application checks.

---

## API overview

Base URL: `/api` (local). Webhook: `/webhook`.

| Area | Endpoints |
|---|---|
| Auth | `POST /auth/register`, `POST /auth/login`, `POST /auth/refresh-token`, `POST /auth/logout` |
| Movies | `GET /movies`, `GET /movies/:id`, `POST /movies` (admin), `PATCH /movies/:id` (admin), `DELETE /movies/:id` (admin, archives) |
| Screens & seats | `GET /screens`, `GET /screens/:id`, `GET /screens/:screenId/seats`, `POST /screens` (admin), `PATCH /screens/:id` (admin), `PATCH /screens/:id/archive` (admin), `PATCH /screens/:id/restore` (admin), `POST /screens/:screenId/seats` (admin), `PATCH /screens/:screenId/seats/:seatId/pricing` (admin) |
| Showtimes | `GET /showtimes`, `GET /showtimes/:id`, `GET /showtimes/:id/seats`, `POST /showtimes` (admin), `PATCH /showtimes/:id` (admin), `DELETE /showtimes/:id` (admin), `PATCH /showtimes/:id/seats/:seatId/price` (admin) |
| Reservations | `GET /reservations`, `GET /reservations/:id`, `POST /reservations`, `POST /reservations/create-payment-intent`, `PATCH /reservations/:id/cancel`, `GET /reservations/:id/receipt`, `GET /reservations/:id/receipt/pdf` |
| Admin reports | `GET /admin/reservations` (paginated, filter by status / movie / date) |
| Stripe webhook | `POST /webhook` (signature-verified) |

Protected routes require `Authorization: Bearer <access-token>`. Admin routes additionally require `role: admin` in the token.

---

## Running locally

```bash
# Backend
cd server
npm install
cp .env.example .env   # fill in DB URL, Stripe keys, JWT secrets
npm run migrate up
npm run dev            # port 3000

# Frontend (new terminal)
cd client
npm install
cp .env.example .env   # set VITE_STRIPE_PUBLISHABLE_KEY
npm run dev
```

For local Stripe webhooks, forward events to `http://localhost:3000/webhook` with the Stripe CLI and use the provided signing secret as `STRIPE_WEBHOOK_SECRET`.

Optional seed data: `node seed.js` (don't run it twice unless duplicates are fine).

---

## Environment variables

**Backend (`server/.env`):**

```env
PORT=3000
DATABASE_URL=postgresql://USER:PASSWORD@HOST:5432/DATABASE_NAME
STRIPE_SECRET_KEY=sk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...
JWT_SECRET=...
REFRESH_TOKEN_SECRET=...
```

**Frontend (`client/.env`):**

```env
VITE_API_BASE_URL=/api
VITE_PROXY_TARGET=http://localhost:3000
VITE_STRIPE_PUBLISHABLE_KEY=pk_test_...
```

Only the publishable key belongs in the frontend. Secrets stay on the server.

---

## Security

- Passwords hashed with bcrypt
- Separate secrets + expirations for access and refresh tokens
- Admin routes require both a valid token and the `admin` role
- Reservation creation validates IDs, rejects duplicates, and **recalculates totals server-side**
- Seat locking via PostgreSQL transactions + row locks
- Webhook signature verified against the raw body
- Refunds use an idempotency key
- Parameterized SQL everywhere
- Receipt/reservation endpoints check ownership

---

## Testing

I tested this **manually** throughout development:

- Postman for all API endpoints (auth, movies, screens, showtimes, reservations)
- Stripe CLI for forwarding webhook events locally (success, failure, refund)
- pgAdmin for inspecting DB state after transactions and the expiry worker
- End-to-end UI flows for booking, payment, cancellation, receipts
- Concurrency checks by attempting to book the same seat from two sessions

**I did not write an automated test suite.** If I rebuilt this today, that's the first thing I'd add — particularly around reservation concurrency and webhook handling. I've listed it under Future Improvements.

---

## Known limitations

Things that are true about the current code:

- No automated test suite (tested manually — see above)
- No password change or profile edit endpoints
- Cancelling a paid reservation releases seats but doesn't auto-refund
- Failed payments leave a hold until cancelled or the 10-minute expiry runs
- The expiry worker releases seats but doesn't proactively update payment status or refund unless a later Stripe event triggers it
- Status fields are mostly enforced in application code, not DB `CHECK` constraints
- `reservations.user_id` has no DB foreign key to `users.id`
- `screens.total_capacity` isn't auto-synced with generated seats
- Tokens are stored in `localStorage`
- Client-side role comes from the JWT payload (role changes need a new token)
- CORS is restricted to the configured frontend origin

---

## If I had more time

- Automated tests for auth, seat concurrency, webhooks, admin rules
- Move tokens to HTTP-only cookies
- DB constraints + indexes for status fields and ownership
- Proper refund flow for user-initiated cancellation of paid bookings
- Better worker observability + retry handling
- Rate limiting, structured logging, health checks
- Profile editing / password change
- OpenAPI/Swagger docs

---

## About

Built by **Fuzail Nizamani** as a portfolio project.

- GitHub: https://github.com/fuzailnizamani
- Live: https://movie-reservation-system-api.vercel.app/
