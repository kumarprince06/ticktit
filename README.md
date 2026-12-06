# 🎟️ Ticktit: Book Tickets Together

*Tickit karo, seat pakdo. Book with your gang, not alone.*

Ticktit is a movie-ticket booking platform built around **group booking**. Friends create a group, pick seats together on a shared seat map, and **split the payment fairly by seat**, so no one has to pay for everyone and chase the money afterwards.

![Java 21](https://img.shields.io/badge/Java-21-orange) ![Spring Boot 4.1](https://img.shields.io/badge/Spring%20Boot-4.1-brightgreen) ![React 18](https://img.shields.io/badge/React-18-blue) ![License: MIT](https://img.shields.io/badge/License-MIT-lightgrey)
<!-- Add the CI badge here once GitHub Actions is set up -->

**Live demo:** coming soon · **Docs:** [docs/](docs/README.md) · **Decisions:** [ADRs](docs/adr/README.md)

<!-- Screenshots: save images in docs/screenshots/ and uncomment.
<p>
  <img src="docs/screenshots/group.png" width="32%" alt="Group page with invite link">
  <img src="docs/screenshots/seat-map.png" width="32%" alt="Shared seat map">
  <img src="docs/screenshots/split-pay.png" width="32%" alt="Split payment by seat">
</p>
-->

## The problem

Movie apps are built for one person. When friends go together, one person books every seat, pays the full amount, then chases everyone on WhatsApp for their share, often for weeks. Choosing seats is a screenshot-and-wait exercise in the group chat.

## What Ticktit does

| Feature | How it works | Status |
| --- | --- | --- |
| **Group-first booking** | Create a group for a show, share a 6-character code or link; friends preview it without an account and join with Google in seconds | Built |
| **Shared seat map** | Every member sees the same map with names on assigned seats (refreshes every 2 s) | Built |
| **All-or-nothing seat locks** | The leader locks seats for 5 minutes; either every seat is held or none is | Built |
| **Split Pay, fair by seat** | Each member pays for their own seats (ticket + fee + GST on the fee), so a recliner costs more than a classic seat | Built |
| **Pay For All** | The leader can pay whatever is still unpaid at any time | Built |
| **Payments and refunds** | Razorpay checkout, HMAC-verified webhooks, automatic refunds, invoice numbers | Built |
| **Sign-in** | Email + password with email OTP, or Google; short-lived access tokens with rotating refresh tokens | Built |
| Notifications over Kafka | Transactional outbox → Kafka → email consumer ([ADR-004](docs/adr/ADR-004-kafka-notifications.md), [ADR-008](docs/adr/ADR-008-transactional-outbox.md)) | Planned |
| Real-time seat map | WebSocket instead of polling ([ADR-014](docs/adr/ADR-014-polling-now-websocket-later.md)) | Planned |
| Signed QR tickets | One QR per seat, one-time check-in ([ADR-016](docs/adr/ADR-016-signed-qr-tickets.md)) | Planned |
| Mobile app | `app/` | Planned |

## Architecture

A **modular monolith**: one Spring Boot service split into modules (auth, catalog, group, booking, payment, notification) with a generic booking core, so movies are one "vertical" and other event types can plug in later ([ADR-007](docs/adr/ADR-007-generic-booking-core.md)).

```mermaid
flowchart LR
    W[React web app<br/>Vite · TypeScript] -->|REST + JWT| API
    subgraph API[Spring Boot API]
        AUTH[auth] --- CAT[catalog]
        CAT --- GRP[group]
        GRP --- BK[booking]
        BK --- PAY[payment]
        PAY --- NOTIF[notification]
    end
    API --> PG[(PostgreSQL 16)]
    API --> RD[(Redis 7<br/>seat locks)]
    PAY <-->|checkout + signed webhooks| RZP[Razorpay]
    NOTIF --> SMTP[Email<br/>Mailpit locally]
```

Full design: [architecture.md](docs/architecture.md) · [api.md](docs/api.md) · [db-design.md](docs/db-design.md)

## Engineering highlights

- **No seat is ever sold twice.** Seat holds are taken with an atomic Redis Lua script: all seats or none, released only by their holder. Postgres then confirms a seat only if it is still `AVAILABLE`, as a second line of defence. If Redis is down, Ticktit refuses to lock rather than risk double-selling ([ADR-003](docs/adr/ADR-003-redis-seat-lock.md), [ADR-015](docs/adr/ADR-015-fail-closed-when-redis-down.md)).
- **Every money-changing call is safe to retry.** Clients send an `Idempotency-Key`; the key, the work and the stored response commit in one transaction, so a double tap or network retry returns the same result instead of charging twice ([ADR-010](docs/adr/ADR-010-idempotency-per-attempt.md)).
- **Payments you can trust.** Razorpay webhooks are HMAC-verified and processed exactly once; refunds run automatically; all money is stored as integer paise ([ADR-009](docs/adr/ADR-009-money-in-paise-and-price-model.md), [ADR-011](docs/adr/ADR-011-async-payment-gateway.md)).
- **Deadlines enforced by the database.** Lock expiry and payment windows are stored in Postgres and enforced by scheduled jobs, so a restart never loses a deadline ([ADR-013](docs/adr/ADR-013-deadlines-in-db-with-scheduler.md)).
- **Secure sessions.** 15-minute access tokens, 7-day refresh tokens that rotate on every use, and rate-limited auth endpoints ([ADR-017](docs/adr/ADR-017-email-otp-and-google-sign-in.md)).
- **Virtual threads** handle email sending and slow I/O cheaply.

## Tech stack

| Layer | Technology |
| --- | --- |
| Backend | Java 21, Spring Boot 4.1, Spring Security (OAuth2 resource server, JWT), Spring Data JPA, Flyway |
| Data | PostgreSQL 16, Redis 7 |
| Payments | Razorpay (test mode) |
| Frontend | React 18, TypeScript, Vite |
| Local infrastructure | Docker Compose: PostgreSQL, Redis, Kafka, Mailpit |
| Testing | JUnit 5, Mockito, k6 load tests |

## Project structure

```
ticktit/
├── backend/            Spring Boot API (modules: auth, movie, group, booking, payment, notification)
├── frontend/           React web app
├── app/                Mobile app (planned)
├── docs/               PRD, SRS, architecture, API, database design, ADRs, runbook
├── loadtest/           k6 load tests (seat race + browsing)
└── docker-compose.yml  Local PostgreSQL, Redis, Kafka, Mailpit
```

## Run it locally

**Prerequisites:** JDK 21, Node 20+, Docker.

**1. Start the infrastructure**

```bash
docker compose up -d
```

**2. Start the backend** (port 8081)

```bash
cd backend
export JWT_SECRET=$(openssl rand -base64 64 | tr -d '\n')
./mvnw spring-boot:run
```

Demo cinemas, movies and a rolling 7-day show schedule are seeded automatically (`DEMO_DATA=true` by default).

**3. Start the frontend** (port 5173)

```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:5173. Emails (sign-up links, OTPs) arrive in Mailpit at http://localhost:8025.

### Configuration

| Variable | Required | Purpose |
| --- | --- | --- |
| `JWT_SECRET` | Yes | Base64 secret, at least 32 bytes (`openssl rand -base64 64`) |
| `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET` | For payments | Razorpay test-mode keys |
| `RAZORPAY_WEBHOOK_SECRET` | For webhooks | Set when a webhook is configured in the Razorpay dashboard |
| `GOOGLE_CLIENT_ID` | Optional | Enables Google sign-in (backend); `VITE_GOOGLE_CLIENT_ID` for the frontend |
| `MAIL_HOST`, `MAIL_PORT` | Optional | Defaults to Mailpit on `localhost:1025` |
| `DEMO_DATA` | Optional | `false` turns off the demo catalogue (always off in production) |

More detail in [RUNBOOK.md](docs/RUNBOOK.md).

## Testing

```bash
cd backend
./mvnw test        # 83 tests: unit and web-layer
```

Load tests with k6 live in [loadtest/](loadtest/README.md):

- **Seat race:** 200 groups try to lock the same 10 seats at the same moment; afterwards a SQL check proves no seat is held by two bookings.
- **Browse:** 200 concurrent users move through cities → movies → shows → seat map.

## Performance

Results will be published here after the first load-test run (see [loadtest/README.md](loadtest/README.md)).

## Documentation

| Document | What it covers |
| --- | --- |
| [PRD](docs/PRD.md) · [SRS](docs/SRS.md) · [User stories](docs/USER-STORIES.md) | Problem, requirements, scope |
| [Unique features](docs/UNIQUE-FEATURES.md) | What makes Ticktit different, and why |
| [Architecture](docs/architecture.md) · [API](docs/api.md) · [Database](docs/db-design.md) · [Storage](docs/STORAGE.md) | System design |
| [Payments](docs/PAYMENT.md) · [Refunds](docs/REFUND.md) · [QR tickets](docs/TICKETS-QR.md) | Money and ticket rules |
| [Threat model](docs/THREAT-MODEL.md) · [Privacy](docs/PRIVACY.md) | Security and data handling |
| [Test plan](docs/TEST-PLAN.md) · [Scenarios](docs/SCENARIOS.md) · [Runbook](docs/RUNBOOK.md) | Testing and operations |
| [Changelog](docs/CHANGELOG.md) | What changed, release by release |

### Architecture decisions

| ADR | Decision |
| --- | --- |
| [001](docs/adr/ADR-001-monorepo.md) | Monorepo |
| [002](docs/adr/ADR-002-postgresql.md) | PostgreSQL |
| [003](docs/adr/ADR-003-redis-seat-lock.md) | Redis seat locks |
| [004](docs/adr/ADR-004-kafka-notifications.md) | Kafka for notifications |
| [005](docs/adr/ADR-005-jwt-auth.md) | JWT authentication |
| [006](docs/adr/ADR-006-spring-boot.md) | Spring Boot |
| [007](docs/adr/ADR-007-generic-booking-core.md) | Generic booking core |
| [008](docs/adr/ADR-008-transactional-outbox.md) | Transactional outbox |
| [009](docs/adr/ADR-009-money-in-paise-and-price-model.md) | Money in paise and the price model |
| [010](docs/adr/ADR-010-idempotency-per-attempt.md) | Idempotency per attempt |
| [011](docs/adr/ADR-011-async-payment-gateway.md) | Async payment gateway |
| [012](docs/adr/ADR-012-auth-tokens-and-phone-otp.md) | Auth tokens and phone OTP |
| [013](docs/adr/ADR-013-deadlines-in-db-with-scheduler.md) | Deadlines in the database with a scheduler |
| [014](docs/adr/ADR-014-polling-now-websocket-later.md) | Polling now, WebSocket later |
| [015](docs/adr/ADR-015-fail-closed-when-redis-down.md) | Fail closed when Redis is down |
| [016](docs/adr/ADR-016-signed-qr-tickets.md) | Signed QR tickets |
| [017](docs/adr/ADR-017-email-otp-and-google-sign-in.md) | Email OTP and Google sign-in |

## Author

**Prince Kumar Sharma** · [GitHub](https://github.com/kumarprince06)
<!-- Add your LinkedIn URL here -->

## License

[MIT](LICENSE)
 