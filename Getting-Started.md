# Getting Started with graphsign.ink

This guide provides step-by-step instructions for cloning, configuring, building, running, and testing **graphsign.ink** in your local development environment.

---

## 📋 System Prerequisites

Ensure you have the following prerequisites installed on your system before proceeding:

| Requirement | Supported Version | Notes |
| :--- | :--- | :--- |
| **Node.js** | `v18.0.0` or higher (`v20+` LTS recommended) | Runtime environment |
| **pnpm** | `v9.0.0` or higher | Fast, disk space efficient package manager |
| **PostgreSQL** | `v15.0` or higher | Local Postgres or cloud provider (e.g. Neon, Supabase) |
| **Git** | `v2.30` or higher | Version control |

---

## 🚀 Quick Start Guide

### 1. Clone the Repository

Clone the project repository from GitHub and navigate into the project workspace:

```bash
git clone https://github.com/graphomy/graphsign.ink.git
cd graphsign.ink
```

### 2. Install Dependencies

Install all dependencies across monorepo packages using `pnpm`:

```bash
pnpm install
```

### 3. Environment Configuration

Copy the example environment configuration template to create your local `.env` file:

```bash
cp .env.example .env
```

Open `.env` and configure your settings:

```env
# ── Database Connection (PostgreSQL 15+) ──────────────────────────────
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/graphsign?schema=public"

# ── API Worker Service (Hono Cloudflare Worker) ───────────────────────
NEXT_PUBLIC_API_URL="http://localhost:8787"

# ── Web Application URL (Next.js App Router) ──────────────────────────
WEB_URL="http://localhost:3000"

# ── Email Delivery (Optional: Leave blank for console logging in dev) ─
RESEND_API_KEY=""
EMAIL_FROM="noreply@example.com"

# ── Session Security ──────────────────────────────────────────────────
JWT_SECRET="development-insecure-jwt-secret-min-32-chars-long"

# ── Timestamp Authority (RFC 3161) ──────────────────────────────────
TSA_PRIMARY_URL="http://timestamp.digicert.com"
TSA_FALLBACK_URL="http://timestamp.sectigo.com"
TSA_FALLBACK2_URL="https://freetsa.org/tsr"
```

> [!TIP]
> In local development, leaving `RESEND_API_KEY` blank will automatically log verification and signing links directly to the API console instead of attempting to send outbound emails.

### 4. Database Setup & Prisma Schema Synchronization

Generate the Prisma Client and push the schema migrations to your PostgreSQL database:

```bash
# Generate Prisma Client types
pnpm --filter @graphsign/db exec prisma generate

# Synchronize database schema
pnpm --filter @graphsign/db exec prisma db push
```

### 5. Running the Application Locally

#### Option A: Start Full Stack (All Services)

To launch the Next.js web application and the Hono API worker service concurrently:

```bash
pnpm dev
```

#### Option B: Run Services Individually

* **API Worker Service (Hono on Cloudflare Worker)**:
  ```bash
  pnpm --filter @graphsign/api dev
  ```
  *API available at:* [http://localhost:8787](http://localhost:8787)

* **Web Frontend (Next.js 15 App Router)**:
  ```bash
  pnpm --filter @graphsign/web dev
  ```
  *Web UI available at:* [http://localhost:3000](http://localhost:3000)

---

## 🧪 Testing & Code Quality

graphsign.ink enforces strict automated test coverage across all packages:

```bash
# Run all unit and integration test suites
pnpm test

# Run tests in interactive UI mode
pnpm --filter @graphsign/api test
pnpm --filter @graphsign/web test

# Run ESLint validation across the monorepo
pnpm lint

# Execute type checking and production build
pnpm build
```

---

## 📂 Monorepo Architecture Layout

```
graphsign.ink/
├─ apps/
│  ├─ web/              # Next.js 15+ App Router — document editor, signer portal, dashboards
│  └─ api/              # Hono on Cloudflare Workers — REST API, state machine, webhook dispatcher
├─ services/
│  ├─ signing/          # JVM service (EU DSS / PDFBox) — CSC PAdES sealing & timestamping
│  └─ workers/          # Background worker queues (cron triggers, automated expiry)
├─ packages/
│  ├─ db/               # Prisma ORM schema, RLS policies, migrations, and seed scripts
│  └─ sdk/              # Strongly-typed API client and shared TypeScript interfaces
├─ infra/               # Docker Compose configurations, SoftHSMv2, and Cloudflare deployments
└─ wiki/                # GitHub Wiki documentation sources
```

---

## ❓ Troubleshooting & FAQs

### 1. `@prisma/client` Module Not Found
If you encounter missing Prisma Client types after pulling changes:
```bash
pnpm --filter @graphsign/db exec prisma generate
```

### 2. Port In Use Errors (`3000` or `8787`)
Ensure previous development servers are terminated. You can check active ports:
```bash
# On Linux/macOS:
lsof -i :3000
lsof -i :8787

# On Windows:
netstat -ano | findstr :3000
netstat -ano | findstr :8787
```

### 3. Database Connection Timeouts
Verify that your PostgreSQL server is running and accessible using `psql` or a GUI client (e.g. TablePlus, DBeaver) with the exact connection string defined in `DATABASE_URL`.\n