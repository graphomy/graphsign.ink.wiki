# Organization & Multi-Tenancy Management (FR-002 & FR-003)

The **Organization & Multi-Tenancy** module provides workspace containerization, team hierarchies, custom domain verification, storage quotas, and fine-grained Role-Based Access Control (RBAC).

---

## 🏢 Multi-Tenant Isolation Architecture

graphsign.ink is architected for strict tenant isolation across all layers:

```mermaid
flowchart TD
    Client[Web & API Request] --> Middleware[Auth & Tenant Middleware]
    Middleware -->|Extract orgId & JWT| Guard[enforceTenantActiveStatus]
    Guard --> DB[(PostgreSQL 15+)]
    subgraph PostgreSQL Multi-Tenant Boundary
        DB --> OrgA[Tenant Org A - Documents & Audit]
        DB --> OrgB[Tenant Org B - Documents & Audit]
    end
```

### 1. Tenant Boundaries
* Every agreement, document, template, user, and audit record belongs to exactly one organization (`organisationId`).
* Multi-tenancy isolation is enforced at the database query layer and via API authentication middleware (`enforceTenantActiveStatus()`).
* Cross-tenant data access is strictly blocked by default.

### 2. Organization Lifecycle & Onboarding
* **Creation & Onboarding**: Automatically provisioned upon user onboarding with customizable organization name and unique URL slug.
* **Soft Deletion & Recovery**: Organizations can be deactivated or soft-deleted with configurable data retention policies.
* **Storage Quota Enforcement**: Enforces storage size limits per organization subscription edition with real-time usage tracking in bytes.

### 3. Team Management & Hierarchies
* Organizations can create functional teams (e.g. *Legal*, *Sales*, *HR*, *Procurement*).
* Members can be assigned to teams for scoped document collaboration and template sharing.

### 4. Custom White-Label Domains & DNS Verification
* Organizations can configure custom white-label domains for sending signing invitations.
* Automatically generates **TXT** and **CNAME** DNS verification records with automated polling status checks.

---

## 🛡️ Role-Based Access Control (RBAC)

graphsign.ink implements a permission-driven RBAC model:

| Role | Description | Key Permissions | Scope |
| :--- | :--- | :--- | :--- |
| **owner** | Organization creator or primary executive | Full administrative, billing, deletion, and ownership transfer rights | Full Organization |
| **admin** | Security & workspace administrator | User invites, team management, domain settings, compliance & certificate policies | Full Organization |
| **sender** | Agreement author & workflow manager | Create agreements, place fields, submit for review, send envelopes | Own + Team Resources |
| **viewer** | Read-only auditor or stakeholder | Read-only access to assigned agreements, completed documents, and certificates | Assigned Resources |

### Permission Keys Matrix

| Permission Key | Description | Owner | Admin | Sender | Viewer |
| :--- | :--- | :---: | :---: | :---: | :---: |
| `documents:read` | View agreement metadata & status | ✅ | ✅ | ✅ | ✅ |
| `documents:write` | Create, edit, and send agreements | ✅ | ✅ | ✅ | ❌ |
| `documents:delete` | Archive or delete agreements | ✅ | ✅ | ❌ | ❌ |
| `templates:read` | View published contract templates | ✅ | ✅ | ✅ | ✅ |
| `templates:manage` | Create, edit, and publish templates | ✅ | ✅ | ❌ | ❌ |
| `users:invite` | Invite new members to organization | ✅ | ✅ | ❌ | ❌ |
| `users:manage` | Manage user roles & team assignments | ✅ | ✅ | ❌ | ❌ |
| `org:settings` | View organization settings & usage | ✅ | ✅ | ❌ | ❌ |
| `org:manage` | Update branding, domains & billing | ✅ | ❌ | ❌ | ❌ |
| `audit:read` | Inspect tamper-evident audit logs | ✅ | ✅ | ❌ | ❌ |

---

## 🔌 API Endpoints for Organizations & Teams

| Method | Endpoint | Description | Permission Required |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/v1/organisations` | Create new organization | Authenticated |
| `GET` | `/api/v1/organisations/me` | Fetch active organization details & storage usage | `org:settings` |
| `PATCH` | `/api/v1/organisations/me` | Update organization settings & branding | `org:manage` |
| `DELETE` | `/api/v1/organisations/me` | Soft-delete organization | `org:manage` (Owner only) |
| `POST` | `/api/v1/organisations/teams` | Create functional team | `org:manage` |
| `GET` | `/api/v1/organisations/teams` | List organization teams | `org:settings` |
| `POST` | `/api/v1/organisations/domains` | Register custom domain for DNS verification | `org:manage` |
| `GET` | `/api/v1/organisations/domains` | List custom domains & DNS record status | `org:settings` |
| `GET` | `/api/v1/roles` | List available roles and permissions | Authenticated |\n