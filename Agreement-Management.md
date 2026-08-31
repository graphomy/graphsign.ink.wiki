# Agreement & Document Management (FR-005)

The **Agreement & Document Management** module handles document creation, file uploads, Markdown authoring, semantic versioning, metadata tagging, and change history tracking.

---

## 📄 Creation Modes

### 1. File Upload (PDF / DOCX / MD)
* Authors can upload existing contracts in `.pdf`, `.docx`, or `.md` formats.
* **Security & Integrity Scans**:
  * Scans for password protection / encrypted PDFs and blocks unauthorized uploads.
  * Detects corrupt file headers and invalid MIME types.
* Secure binary storage with cryptographic **SHA-256** checksum calculation upon ingestion.

### 2. Scratch Markdown Document Authoring
* Dual-pane Markdown editor with real-time preview and formatting toolbar (Headings, Bold, Italic, Lists, Tables, Blockquotes).
* Stored as pure Markdown text for lightweight version diffing and automated clause generation.

---

## 🏷️ Agreement Lifecycle State Machine

An agreement moves through the following 10 lifecycle states:

| Status | Meaning | Permitted Operations | Next Allowed States |
| :--- | :--- | :--- | :--- |
| `DRAFT` | Initial authoring phase | Edit content, design fields, submit for review, send, clone, archive | `IN_REVIEW`, `SENT`, `ARCHIVED` |
| `IN_REVIEW` | Under internal review | Reviewer approve/reject, author cancel | `APPROVED`, `REJECTED`, `DRAFT` |
| `APPROVED` | Approved by reviewer | Send for signature, field placement, cancel | `SENT`, `DRAFT` |
| `REJECTED` | Reviewer requested changes | Edit content, adjust fields, re-submit for review | `DRAFT`, `IN_REVIEW` |
| `SENT` | Dispatched to signers | Signers execute, author track/void | `COMPLETED`, `CANCELLED`, `DECLINED`, `EXPIRED` |
| `COMPLETED` | Fully executed by all signers | Download sealed PDF, view Certificate of Authenticity | `ARCHIVED` |
| `CANCELLED` | Voided by author or admin | Read-only archive | `ARCHIVED` |
| `DECLINED` | Declined by a signer | Read-only with decline reason | `ARCHIVED` |
| `EXPIRED` | Deadline passed | Read-only archive | `ARCHIVED` |
| `ARCHIVED` | Hidden from active views | Restore to draft or permanent purge | `DRAFT` |

---

## 🔢 Semantic Versioning & Change History

* **Draft Baselines**: New drafts start at version `0.1`.
* **Minor Revisions**: Edits to drafts bump the minor version (e.g. `0.1` $\rightarrow$ `0.2`).
* **Major Releases**: Activating or sending the agreement promotes the version to `1.0` (and `2.0` on major revisions).
* **Change History Timeline Modal**: Authors can open the History modal to inspect a chronological audit of all edits, version promotions, and actors with localized date formatting (`DD-MON-YYYY HH:mm`).

---

## 🔍 Advanced Search & Filter Presets (INK-117 to INK-122)

* **Faceted Multi-Criteria Filters**: Filter by status (`Signed`, `Active`, `Drafts`, `Archived`), date ranges, and custom tags.
* **Saved Filter Presets**: Users can create, manage, and default reusable filter presets (`/api/v1/search/presets`).
* **Role-Based Privacy Scoping (INK-248)**: Document payload access is strictly scoped to the document author and designated signers. Super administrators are restricted to organizational metadata only and cannot view private document bodies.

---

## 🔌 API Endpoints for Agreements

| Method | Endpoint | Description | Permission Required |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/v1/agreements` | List agreements with filters (`status`, `isArchived`, `tag`, `search`) | `documents:read` |
| `POST` | `/api/v1/agreements/upload` | Upload PDF/DOCX agreement binary | `documents:write` |
| `POST` | `/api/v1/agreements/scratch` | Create agreement from scratch Markdown | `documents:write` |
| `GET` | `/api/v1/agreements/:id` | Get agreement metadata & status | `documents:read` |
| `PUT` | `/api/v1/agreements/:id/draft` | Update draft content or title | `documents:write` |
| `POST` | `/api/v1/agreements/:id/activate` | Activate draft agreement (`0.x` $\rightarrow$ `1.0`) | `documents:write` |
| `POST` | `/api/v1/agreements/:id/clone` | Clone agreement into a new draft | `documents:write` |
| `POST` | `/api/v1/agreements/:id/archive` | Archive / unarchive agreement | `documents:write` |
| `GET` | `/api/v1/agreements/:id/file` | Stream document binary / text | `documents:read` |
| `GET` | `/api/v1/agreements/:id/history` | Retrieve concise change history timeline | `documents:read` |
| `PATCH` | `/api/v1/agreements/:id/tags` | Update metadata tags | `documents:write` |
| `GET` | `/api/v1/search/agreements` | Faceted search across agreements | `documents:read` |
| `GET` | `/api/v1/search/presets` | List saved search filter presets | `documents:read` |
| `POST` | `/api/v1/search/presets` | Create custom filter preset | `documents:write` |\n