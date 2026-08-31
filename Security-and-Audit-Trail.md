# Security & Immutable Audit Trail (FR-011)

The **Security & Immutable Audit Trail** module guarantees tamper-evident compliance, cryptographic token hygiene, and verifiable document history across the graphsign.ink platform.

---

## 🔒 Cryptographic Audit Trail Architecture

### 1. Append-Only Hash Chaining
Every lifecycle action across the platform records an immutable entry into the `AuditLog` table.

* Each record calculates a **SHA-256** digest over:
  * Actor ID & Organization ID
  * Action Type (e.g. `AGREEMENT_CREATED`, `SUBMITTED_FOR_REVIEW`, `SENT_FOR_SIGNATURE`, `RECIPIENT_VIEWED`, `RECIPIENT_SIGNED`, `WORKFLOW_COMPLETED`)
  * Timestamp (ISO 8601 UTC)
  * Client IP address and User-Agent
  * Payload diff / metadata
  * `previousHash`: The SHA-256 hash of the immediate prior log entry.
* **Tamper Evidence**: Any modification to a historical log entry breaks the cryptographic hash chain verification.

### 2. Token Security & Cryptographic Entropy
* Invitation and signing tokens are generated using cryptographically strong 256-bit entropy (`crypto.getRandomValues()`).
* **Zero Plaintext Storage**: Plaintext tokens are transmitted strictly via single-use email links (`/sign/[token]`). Only the SHA-256 hash (`signingTokenHash`) is persisted in the database.

### 3. Isolated Key Custody (PKCS#11) & PAdES B-T Cryptographic Sealing
* **Isolated Key Boundary**: Private keys never leave the key custody service boundary and are operated via PKCS#11 interfaces.
* **PAdES Baseline Sealing**: Completed agreements are sealed with standard PAdES B-T / B-LTA digital signatures and RFC 3161 trusted timestamps from public authorities (DigiCert, Sectigo, FreeTSA).
* **Zero-Knowledge Verification**: The `/verify` portal verifies documents client-side using Web Crypto subtle crypto without uploading raw document contents.

### 4. Role-Based Privacy Boundaries (INK-248)
* **Super Administrator Scoping**: System super administrators can access platform aggregate metrics and metadata, but are cryptographically and logically blocked from accessing private agreement payloads or file binaries.

### 5. Legal & Regulatory Compliance Matrix

| Framework | Jurisdictions | Core Compliance Mechanisms in graphsign.ink |
| :--- | :--- | :--- |
| **ESIGN Act** | United States (Federal) | Explicit electronic consent checkbox, intent capture, certificate of completion |
| **UETA** | United States (State) | Attribution binding (IP, User-Agent, Email), tamper-evident audit logs |
| **eIDAS (SES / AES)** | European Union | Advanced Electronic Signatures with PAdES B-T sealing, unique signer binding |
| **21 CFR Part 11** | FDA Life Sciences | Cryptographic audit trail, two-step signer authentication, immutable logs |

---

## 🛡️ Best Practices for Secure Operation

* **Transport Security**: Enforce TLS 1.2+ for all client and webhook communication.
* **Tenant Isolation**: All database queries must be scoped to the authenticated user's `organisationId`.
* **Credential Hygiene**: Never commit environment secrets, private keys, or API tokens to source control.\n