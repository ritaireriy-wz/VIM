<div align="center">

<img src="docs/images/banner.png" alt="VIM: Rent, simplified." width="100%">

<br>

**A rental management platform for Kenya.** Landlords run properties and tenants, tenants sign leases and pay rent with M-Pesa, and deposits and move-outs follow clear, server-enforced rules.

[![CI](https://github.com/YOUR_USERNAME/vim-rental-app/actions/workflows/ci.yml/badge.svg)](https://github.com/YOUR_USERNAME/vim-rental-app/actions/workflows/ci.yml)
![Status](https://img.shields.io/badge/status-in%20development-7c3aed)
![Django](https://img.shields.io/badge/Django-5.1-092e20?logo=django)
![DRF](https://img.shields.io/badge/DRF-3.15-a30000)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-336791?logo=postgresql&logoColor=white)
![React](https://img.shields.io/badge/React-19-61dafb?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-7-3178c6?logo=typescript&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind-v4-06b6d4?logo=tailwindcss&logoColor=white)

[Why VIM](#why-vim) · [Screens](#the-product) · [Design system](#design-system) · [How it works](#how-it-works) · [Engineering](#engineering-highlights) · [Run it](#getting-started) · [Roadmap](#roadmap)

</div>

> **A solo portfolio project, built like a real product.** VIM is designed, specified and engineered end to end by one person: requirements and risk analysis, a Figma design system, a Django API and a React client. It targets a regulated domain (rent, money, personal data), so the interesting work is in the rules, not the forms. It is in active development; [Status](#status) says exactly what works today.

---

## Why VIM

Renting in Kenya often runs on WhatsApp messages, paper agreements and M-Pesa screenshots. Landlords cannot easily see who has paid. Tenants cannot easily prove they did, or recover a fair share of their deposit.

| Who | What VIM gives them |
| --- | --- |
| **Landlord** | Properties and units, agreement templates, invite links and QR codes, a live view of who has paid |
| **Tenant** | Join by invite, sign the lease in the app, pay with M-Pesa, keep receipts, track the deposit |
| **Tenant Admin** | A delegate (a caretaker or agent) with access to one property only, never the whole account |
| **Customer Support** | Review move-out evidence and decide deposit outcomes |
| **Admin** | Verify landlords and keep the platform healthy |

---

## The product

Mobile-first (390 px), designed in Figma and implemented from the design tokens. These are real screens from the running app.

<table>
  <tr>
    <td align="center" width="25%"><img src="docs/images/onboarding.png" alt="Onboarding" width="100%"><br><sub><b>Onboarding</b><br>Choose how you use VIM</sub></td>
    <td align="center" width="25%"><img src="docs/images/signup-tenant.png" alt="Tenant sign-up" width="100%"><br><sub><b>Tenant sign-up</b><br>Kenyan phone numbers accepted in any common format</sub></td>
    <td align="center" width="25%"><img src="docs/images/signup-validation.png" alt="Validation" width="100%"><br><sub><b>Inline validation</b><br>Plain-language errors, nothing silent</sub></td>
    <td align="center" width="25%"><img src="docs/images/signup-landlord.png" alt="Landlord sign-up" width="100%"><br><sub><b>Landlord sign-up</b><br>Same form, different account type</sub></td>
  </tr>
</table>

---

## Design system

Every colour, type size, radius and icon comes from a small set of tokens defined once in Tailwind v4 (`@theme`), so the UI cannot drift from the design.

<img src="docs/images/design-foundations.png" alt="Colour, type and shape foundations" width="100%">

<details>
<summary><b>Components and states</b></summary>
<br>
<img src="docs/images/design-components.png" alt="Buttons, inputs and other components in every state" width="100%">
</details>

<details>
<summary><b>Icon set</b></summary>
<br>
<img src="docs/images/design-icons.png" alt="The Lucide icons used across VIM" width="100%">
</details>

Typography is Outfit ExtraBold for display and Geist for body text, both self-hosted through Fontsource.

---

## How it works

### Architecture

```mermaid
flowchart LR
    T[Tenant app] --> API
    L[Landlord app] --> API
    A[Admin and support] --> API
    subgraph Server
      API[Django REST API] --> DB[(PostgreSQL)]
      API --> Q[Redis]
      Q --> W[Celery worker]
    end
    API <-->|STK prompt and signed callbacks| P[Payment provider]
    W --> N[Email and SMS]
```

### Paying rent: why the browser is never trusted

A tenant's phone is not a reliable witness. The only thing that marks rent as paid is a signed callback from the payment provider, checked against the invoice.

```mermaid
sequenceDiagram
    autonumber
    actor Tenant
    participant App as VIM app
    participant API as Django API
    participant PSP as Payment provider
    Tenant->>App: Pay rent
    App->>API: POST /payments (invoice id only)
    API->>API: Amount read from the invoice, not the request
    API->>PSP: Send M-Pesa prompt to tenant's phone
    API-->>App: PENDING
    Tenant->>PSP: Enter M-Pesa PIN
    PSP->>API: Signed callback
    API->>API: Verify signature, match invoice, ignore duplicates
    API-->>App: PAID and receipt
```

### Data model

Everyone is a plain user who can rent. A landlord is a user with an optional `LandlordProfile`; staff use flags; delegates get access only through `PropertyDelegation` rows. Full diagram and notes: [`docs/erd.md`](docs/erd.md).

```mermaid
erDiagram
    USER ||--o| LANDLORD_PROFILE : "may be"
    USER ||--o{ PROPERTY : owns
    USER ||--o{ PROPERTY_DELEGATION : "delegate"
    PROPERTY ||--o{ PROPERTY_DELEGATION : scopes
    USER ||--o{ TENANCY : rents
    PROPERTY ||--o{ TENANCY : has
    PROPERTY ||--o{ AGREEMENT_TEMPLATE : "versions"
    TENANCY ||--o| SIGNED_AGREEMENT : signs
    TENANCY ||--o{ PAYMENT : generates
    TENANCY ||--o| DEPOSIT_CLAIM : "on exit"
    DEPOSIT_CLAIM ||--o{ MOVEOUT_PHOTO : evidence
```

### Tenancy lifecycle

```mermaid
stateDiagram-v2
    [*] --> PENDING
    PENDING --> ACTIVE: landlord approves
    PENDING --> REJECTED: landlord rejects
    ACTIVE --> EXIT_REQUESTED: tenant gives notice
    EXIT_REQUESTED --> EXITED: move-out complete
    REJECTED --> [*]
    EXITED --> [*]
```

**The exit rule:** a tenant who gives less than one month's notice forfeits half the deposit. Otherwise support reviews the move-out photos and decides. The server applies the rule; the client only displays it.

---

## Engineering highlights

- **A safe identity migration.** Moving from a single `role` column to "one user, optional landlord profile, staff flags" was a data migration, not a rewrite. It maps existing rows forward, is reversible, and was verified by round-tripping. A generated migration that would have dropped data was replaced with a hand-written rename.
- **No privilege escalation at sign-up.** The client may only choose `TENANT` or `LANDLORD`. Staff accounts cannot be created through the API at all.
- **Database-level guarantees.** Case-insensitive unique email (`Lower(email)`), unique phone number, UUID primary keys, and unique delegate-per-property constraints, enforced by the database rather than only by application code.
- **Money rules written down before code.** Idempotent callbacks, amounts taken from invoices, and explicit payment states (pending, paid, failed, cancelled, timed out) are specified up front. See [Known gaps](#known-gaps) for what is still open.
- **Frontend contract first.** The sign-up screen talks to a typed API client with a mock mode, so the UI is developed and tested before the endpoint exists and switches over with one environment flag.
- **Quality gates in CI.** Backend: flake8, black, bandit, `manage.py check`, pytest with coverage. Frontend: lint, tests, type-checked build on Node 22.

### Key decisions

| Decision | Choice | Why |
| --- | --- | --- |
| Identity model | One user, optional landlord profile, staff flags, per-property delegation | Matches how people really rent and removes role escalation through sign-up |
| Onboarding | Invite-led (landlord shares a link or code) | Works with zero listings; search comes in Phase 2 |
| Rent confirmation | Only a verified provider callback marks a payment paid | A browser redirect can be faked |
| Deposit custody | Landlord holds it in the MVP; escrow only with a licensed partner later | Avoids acting as a regulated payment institution |
| Terminology | "Landlord" in the product and the code | One word everywhere |

### Security approach

- The role is never accepted from the browser; the server ignores everything except the two sign-up choices.
- Session cookies that are httpOnly and secure, with CSRF protection; no tokens in local storage.
- One permission layer, deny by default, covered by tests that try every endpoint with another landlord's identifiers (planned for Sprints 1 and 2).
- Verification codes and invite tokens are stored hashed, with expiry and attempt limits.
- Payment callbacks are signature-checked and idempotent; amounts come from the invoice, never from the request.
- Code scanning in CI with bandit; dependency audits (pip-audit, npm audit) are planned.

### Tech stack

| Layer | Choices |
| --- | --- |
| Backend | Python, Django 5.1, Django REST Framework, django-guardian (object permissions) |
| Data | PostgreSQL 16, Redis 7 |
| Background jobs | Celery |
| Frontend | React 19, TypeScript, Vite, Tailwind CSS v4, react-router, react-hook-form, zod, Lucide icons |
| Quality | pytest, vitest and Testing Library, flake8, black, bandit, oxlint |
| DevOps | Docker Compose, GitHub Actions (backend and frontend jobs) |
| Design | Figma (mobile-first), implemented with a Figma to code workflow |

---

## Getting started

Python 3.12, Node 22, and optionally Docker.

<details open>
<summary><b>Option A: Docker (matches CI)</b></summary>

```bash
cp backend/.env.example backend/.env      # then set DJANGO_SECRET_KEY
docker compose up --build
docker compose exec web python manage.py migrate
docker compose exec web python manage.py createsuperuser
```

The API runs on `http://localhost:8000` and the admin on `/admin/`.
</details>

<details>
<summary><b>Option B: run natively</b></summary>

```bash
# backend
cd backend
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements-dev.txt
cp .env.example .env                      # set DJANGO_SECRET_KEY; for a quick start use
                                          # DATABASE_URL=sqlite:///db.sqlite3
python manage.py migrate
python manage.py runserver

# frontend (in another terminal)
cd frontend
npm install
cp .env.example .env.local                # VITE_USE_MOCK_API=true runs without the backend
npm run dev                               # http://localhost:5173
```
</details>

| Task | Command |
| --- | --- |
| Backend tests | `pytest` (from `backend/`) |
| Format and lint | `black .` and `flake8 . --max-line-length=100 --exclude=migrations` |
| Security scan | `bandit -r . -x ./tests,./migrations -ll` |
| Frontend tests | `npm test` (from `frontend/`) |
| Frontend lint and build | `npm run lint && npm run build` |

<details>
<summary><b>Project structure</b></summary>

```
vim-rental-app/
├── backend/
│   ├── apps/
│   │   ├── accounts/       # User, LandlordProfile, VerificationCode
│   │   ├── properties/     # Property, PropertyDelegation
│   │   ├── tenancies/      # Tenancy (the hinge of the schema)
│   │   ├── payments/       # Payment, RecurringPaymentSchedule
│   │   ├── agreements/     # AgreementTemplate, SignedAgreement
│   │   └── support/        # DepositClaim, MoveOutPhoto, SupportTicket
│   └── config/             # settings, urls, wsgi and asgi
├── frontend/               # React app built from the Figma designs
├── docs/                   # erd.md and images
├── docker-compose.yml      # web, Postgres, Redis, Celery worker
└── .github/workflows/      # CI for backend and frontend
```
</details>

---

## Status

**Done**
- Sprint 0: repository, Docker, CI, 13-model data schema with migrations that apply cleanly.
- Identity model revised (one user, optional landlord profile) with a reversible data migration.
- Frontend foundations: design tokens from Figma, shared components, onboarding and sign-up screens with validation and tests.

**In progress (Sprint 1: identity and access)**
- Registration endpoint with the server-side account-type whitelist (the client already sends `account_type`), email verification, sign-in, password reset.
- Designs for sign-in, verify-code and forgot-password.

## Roadmap

| Sprint | Theme |
| --- | --- |
| 1 | Identity and access |
| 2 and 2b | Landlord core, units, invites, delegation, admin console |
| 3 | Tenancy and agreements |
| 4 | Invoices and provider payments (M-Pesa through a Kenya-native aggregator) |
| 5 | Recurring payments and ledger |
| 6 | Deposit, exit and support |
| 7 | Dashboards and notifications |
| 8 to 10 | Pilot hardening, then Phase 2: property search and roommate finding |

## Known gaps

Tracked openly, because a good design review finds them:

- Payments need an invoice model with line items (rent, service charge, fees) and finer payment states before the M-Pesa screens can be accurate.
- The exit journey (give notice, move-out photos) has backend rules but no screens yet.
- Some early designs say "escrow", which the MVP does not offer.
- Stripe is listed as a provider, but a Kenya-friendly aggregator is likely needed; the choice is still open.
- Backend test coverage is thin; permission-matrix tests arrive with Sprints 1 and 2.

## Compliance note

VIM handles rent, money and personal data in Kenya. Before any real money or real tenant data, it needs review of payment-service licensing, the Data Protection Act 2019, e-signature validity for agreements, and tax treatment. Nothing here is legal advice, and payments run against provider sandboxes only.

---

<div align="center">

Built by **Rita Nyakio Ireri** · [LinkedIn](https://www.linkedin.com/in/rita-irerii/) · [Portfolio](https://www.figma.com/proto/lA3Fco88BZ7Vey0hio4aUF/VIM-RMS?node-id=2-3&t=uFEndYxmfAF4wVL1-1)

<sub>Feedback welcome: open an issue with the screen, endpoint or rule you have in mind. Add a `LICENSE` file before publishing (MIT is common for portfolio projects).</sub>

</div>
