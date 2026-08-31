# Welcome to graphsign.ink

<div align="center">

**An open-source, developer-friendly, and globally compliant electronic signature and agreement workflow platform.**

<br />

[![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL--3.0-blue.svg)](https://www.gnu.org/licenses/agpl-3.0)
[![TypeScript](https://img.shields.io/badge/TypeScript-Strict%20Mode-3178C6?logo=typescript)](https://www.typescriptlang.org/)
[![Next.js 15](https://img.shields.io/badge/Next.js-15%20App%20Router-black?logo=next.js)](https://nextjs.org/)
[![Hono API](https://img.shields.io/badge/Hono-Cloudflare%20Workers-E36002?logo=cloudflare)](https://hono.dev/)
[![PAdES B-T / LTA](https://img.shields.io/badge/PAdES-ETSI%20EN%20319%20142-00599C)](https://www.etsi.org/)
[![Compliance](https://img.shields.io/badge/Compliance-ESIGN%20%7C%20UETA%20%7C%20eIDAS-success)](https://eur-lex.europa.eu/eli/reg/2014/910/oj)

</div>

---

## 🌟 Mission & Architectural Pillars

Organizations should never feel locked into proprietary electronic signature platforms. Every signed document created with **graphsign.ink** remains independently verifiable forever — even if graphsign.ink ceases to exist.

We build around five core principles:

1. **Security First**: Default-deny access control, zero-trust architecture, high-entropy cryptographic tokens, `scrypt` password hashing, and immutable audit logs.
2. **Compliance by Design**: Native architecture designed for ESIGN Act, UETA, eIDAS (SES/AES), and 21 CFR Part 11 requirements.
3. **Open Source First**: AGPL-3.0 open core; completely self-hostable with no vendor lock-in.
4. **API First**: Every capability accessible via versioned RESTful APIs; Web UI is built cleanly as an API client.
5. **Multi-Tenant Isolation**: Built-in tenant isolation enforced at the database layer with strict organization scoping and storage quotas.

---

## 📑 Feature Overview (Implemented Modules)

### 📄 Agreement & Document Management
* Support for uploading `.pdf`, `.docx`, and `.md` documents with file corruption and password-protection detection.
* Live dual-pane Markdown scratch editor with formatting toolbar and instant preview.
* Semantic document versioning (`v0.1` draft baseline, auto-incrementing minor/major version bumps upon activation).
* Dedicated status tabs for Active agreements, Drafts, and Archived records.
* Interactive change history timeline modal and metadata tagging.

### 🎨 Visual Document Editor & Field Placement
* Multi-page visual canvas with zoom controls (50% to 200%), fit-to-width, and left-hand thumbnail navigation.
* Rich field palette: **Signature**, **Initials**, **Text**, **Date**, **Email**, **Company**, **Checkbox**, **Radio Group**, **Dropdown**.
* Multi-party recipient assignment with distinct color coding per envelope participant.
* Property inspector for required toggles, email/number/regex validation rules, and custom placeholders.
* Interactive **Preview Mode** with participant switcher to simulate signer inputs before dispatch.

### 🔄 Governed Workflow Engine & Signer Portal
* State machine lifecycle: `DRAFT` $\rightarrow$ `IN_REVIEW` $\rightarrow$ `APPROVED` / `REJECTED` $\rightarrow$ `SENT` $\rightarrow$ `COMPLETED` / `CANCELLED` / `EXPIRED` / `DECLINED`.
* Internal review submission and reviewer approval/rejection workflows with feedback comments.
* **Sequential vs Parallel Signing Order**: Tiered routing with automatic step advancement upon completion.
* Public **Signer Portal** (`/sign/[token]`) supporting Drawn canvas and Typed cursive signatures.
* **Dynamic Conditional Logic**: Real-time evaluation of trigger rules (`SHOW`, `HIDE`, `REQUIRE`).
* Automated view tracking beacons and cancellation/expiry handling.

### 👥 Identity, Multi-Tenancy & RBAC
* User registration, secure email verification, and password reset.
* Time-based One-Time Password (TOTP) Multi-Factor Authentication (MFA) compliant with RFC 6238.
* Organization workspaces, team hierarchies, custom domain verification DNS records, and storage quotas.
* Fine-grained Role-Based Access Control (`owner`, `admin`, `sender`, `viewer`).

### 🔏 Cryptographic Signing & PAdES Verification (INK-18)
* **PAdES Baseline B-T / B-LTA Sealing**: Cryptographically seals completed agreements with digital signatures and RFC 3161 timestamps.
* **Certificate Custody (PKCS#11)**: Generates self-signed X.509 certificates with custom identity credentials (CN, O, OU, L, ST, C, EMAIL) or imports Bring Your Own (BYO) corporate commercial certificates with full intermediate chains.
* **RFC 3161 Multi-TSA Failover**: Automated timestamping via DigiCert, Sectigo, and FreeTSA.
* **Cloud Signature Consortium (CSC v2.2)**: Remote signature API at `/csc/v2/` for OAuth-based credential authorization and hash signing.
* **Public 3-Tier Verification Portal (`/verify`)**: Zero-knowledge browser subtle crypto verification, QR badge scanning, and downloadable Certificates of Authenticity.

### 🔍 Advanced Search & Saved Presets (INK-117 to INK-122)
* Global unified search across documents, templates, and recipients.
* Faceted multi-criteria filtering with custom saved filter presets.

### 🛡️ Immutable Audit Trail (FR-011)
* Cryptographic SHA-256 hash-chained audit logging (`previous_hash` $\rightarrow$ `current_hash`).
* Tamper-evident logging of every lifecycle transition, draft revision, view event, and signature execution.

---

## 🏗️ Technology Stack

| Layer | Technology | Details |
| :--- | :--- | :--- |
| **Language** | TypeScript (Strict Mode) | End-to-end type safety across web frontend and API |
| **Frontend** | Next.js 15+ (App Router), React 19 | Responsive UI, Tailwind CSS, PDF.js rendering |
| **API Backend** | Hono Framework | Edge-compatible, deployed on Cloudflare Workers |
| **Database & ORM** | PostgreSQL 15+ / Neon Postgres | Prisma ORM with connection pooling |
| **Authentication** | Web Crypto HMAC-SHA256 JWT | `scrypt` password hashing, RFC 6238 TOTP MFA |
| **Cryptographic Sealing** | JVM Signing Service | PAdES B-T / B-LTA, EU DSS, PDFBox, RFC 3161 TSA |
| **Testing** | Vitest, Testing Library, JSDOM | Comprehensive unit, integration, and E2E suites |

---

## 📖 Wiki Navigation

| Section | Guide | Description |
| :--- | :--- | :--- |
| 🚀 **Foundation** | **[Getting Started](Getting-Started)** | Local setup, prerequisites, environment variables, and testing |
| 🔐 **Identity** | **[Authentication & Identity Management](Authentication-and-Identity)** | User registration, JWT sessions, profile change, and TOTP MFA |
| 🏢 **Tenancy** | **[Organization & Multi-Tenancy](Organization-and-Tenancy)** | Workspaces, teams, custom white-label domains, and RBAC |
| 📄 **Documents** | **[Agreement Management](Agreement-Management)** | File uploads, Markdown scratch editor, lifecycle, and versioning |
| 🎨 **Design** | **[Visual Document Editor & Field Placement](Document-Editor-and-Fields)** | Multi-page canvas, field palette, validation, and preview mode |
| 🔄 **Workflows** | **[Workflow Engine & Signer Portal](Workflow-Engine-and-Signer-Portal)** | Reviews, sequential/parallel routing, signer UI, conditional logic |
| 📑 **Templates** | **[Template Management](Template-Management)** | Reusable contracts, placeholder tags, and publishing governance |
| 🔏 **Trust Core** | **[Cryptographic Signing & Verification](Cryptographic-Signing-and-Verification)** | PAdES B-T/LTA sealing, BYO certificates, RFC 3161, CSC v2.2, portal |
| 🛡️ **Audit** | **[Security & Immutable Audit Trail](Security-and-Audit-Trail)** | SHA-256 hash chaining, token security, and legal compliance |
| 🔌 **Developers** | **[REST API Reference](REST-API-Reference)** | Complete API specifications, endpoints, schemas, and error codes |\n