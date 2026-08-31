# Authentication & Identity Management Guide

This comprehensive guide details the architecture, features, security models, and user workflows for **Authentication & Identity Management** in graphsign.ink, including User Registration, Email Verification, Session Security (JWT), Profile Management, and Time-Based One-Time Password (TOTP) Multi-Factor Authentication Enforcement.

---

## 🔒 Overview & Architecture

graphsign.ink implements a zero-trust, privacy-first identity architecture designed around security, auditability, and compliance:

* **Multi-Tenant Isolation**: PostgreSQL Row-Level Security (RLS) policies isolate organization users.
* **Crypto-Grade Password Security**: Passwords are hashed using `scrypt` with unique cryptographic salts.
* **HMAC-SHA256 JWT Sessions**: State-of-the-art token-based session management running natively via Web Crypto API (`crypto.subtle`).
* **Full Audit Trail**: Every identity event (registration, login, profile update, MFA enablement, session logout) is written to an immutable append-only audit log with IP address and user-agent metadata.

---

## 🔑 Authentication & Registration Flows

### 1. User Registration (`POST /api/v1/auth/register`)
* Registers a new user within the organisation.
* **Password Requirements**: Minimum 8 characters, containing uppercase, lowercase, numbers, and special symbols.
* Automatically generates an email verification token (stored as SHA-256 hash).
* Sends a verification email containing a 24-hour expiration token link.

### 2. Email Verification (`POST /api/v1/auth/verify-email`)
* Verifies the user's account using the token received in the verification email.
* Activates the account status from `pending_verification` to `active`.
* Resend verification endpoint (`POST /api/v1/auth/resend-verification`) allows requesting a fresh token if expired.

### 3. Sign In (`POST /api/v1/auth/login`)
* Authenticates credentials against the stored `scrypt` hash.
* Evaluates Multi-Factor Authentication (MFA) requirements:
  * **MFA Enabled on User Account**: Returns `{ mfaRequired: true, mfaTicket }`.
  * **MFA Enforced by Organisation Policy for User Role**: Returns `{ mfaSetupRequired: true, mfaTicket }`.
  * **Standard Access**: Issues signed JWT token in `HttpOnly`, `Secure`, `SameSite=Strict` cookie (`graphsign_session`).

### 4. Password Reset Flow
* `POST /api/v1/auth/forgot-password`: Generates single-use 1-hour password reset token and dispatches reset email.
* `POST /api/v1/auth/reset-password`: Validates reset token, updates password hash, and revokes all active user sessions.

---

## 👤 Profile & Email Change (INK-46)

Users can manage profile settings from the `/settings/profile` interface:

* **Profile Updates (`PUT /api/v1/auth/profile`)**: Update full name and preferred timezone.
* **Primary Email Change Workflow**:
  1. User submits a new email address.
  2. The system stores the new address in `pendingEmail` and dispatches a verification token to the new address.
  3. User clicks the verification link (`POST /api/v1/auth/profile/verify-email-change`).
  4. The primary `email` is updated, `pendingEmail` is cleared, and an audit event (`user.email_changed`) is recorded.

---

## 🛡️ Secure Session & JWT Token Management (INK-43 & INK-47)

### 1. Web Crypto HMAC-SHA256 JWT Tokens
* Tokens are cryptographically signed using the Web Crypto API (`crypto.subtle`).
* **Token Payload**: Contains `sub` (userId), `orgId` (organisationId), `email`, `role`, `jti` (unique token identifier), `iat` (issued at), and `exp` (expires at).

### 2. Cookie & Transport Security
* Sessions are stored in `HttpOnly`, `Secure`, `SameSite=Strict` cookies (`graphsign_session`), preventing XSS access and CSRF attacks.
* Header fallback (`Authorization: Bearer <token>`) is fully supported for programmatic REST API integrations.

### 3. Backend Invalidation & Token Revocation on Logout (`POST /api/v1/auth/logout`)
* Logging out immediately adds the JWT token's `jti` to the backend revoked token list.
* Expires the `graphsign_session` cookie (`Expires=Thu, 01 Jan 1970 00:00:00 GMT`).
* Subsequent requests using a revoked token signature are rejected with `401 Unauthorized`.

### 4. Tamper Detection & Expiry Validation
* Any modification to the JWT header, payload, or signature causes cryptographic verification failure.
* Tampered or expired tokens trigger automatic sign-out and redirect to `/login?timeout=true`.

### 5. Organisation Session Timeout Controls
* Admins can configure automatic inactivity timeouts (e.g. 15, 30, 60 minutes) via `PUT /api/v1/auth/session-settings`.

---

## 📱 Multi-Factor Authentication (TOTP) & Enforcement (INK-44 & INK-45)

### 1. Authenticator App Compatibility
graphsign.ink fully supports standard RFC 6238 Time-Based One-Time Password (TOTP) authenticator applications:
* Google Authenticator
* Authy
* Microsoft Authenticator
* 1Password / Bitwarden / Apple Keychain

### 2. Personal MFA Setup (`/settings/security`)
1. **Initiate Setup (`POST /api/v1/auth/mfa/setup`)**: Generates 20-byte Base32 secret key, standard `otpauth://` URI, and SVG QR Code.
2. **Scan & Verify (`POST /api/v1/auth/mfa/verify-setup`)**: User enters 6-digit TOTP code. System validates code (with $\pm$30s clock skew window), activates `mfaEnabled=true`, and issues **8 single-use emergency backup recovery codes**.
3. **Disable MFA (`POST /api/v1/auth/mfa/disable`)**: Disables TOTP and clears secrets with audit log event (`user.mfa_disabled`). Requires password confirmation.

### 3. Two-Step TOTP Sign In (`POST /api/v1/auth/login/mfa`)
When logging in with credentials on an MFA-enabled account, the user is prompted for a 6-digit verification code before receiving a session token.

### 4. Organisation & Role-Level MFA Enforcement
Admins can manage mandatory MFA policies under `/settings/security`:
* **Enforcement Toggle**: Enforce MFA across the organisation.
* **Target Role Selection**: Restrict enforcement to specific account roles (`Admins`, `Senders`, `Standard Users`).
* **Forced Setup at Sign-In**: Un-configured users matching enforced roles are blocked upon password login and presented with a forced MFA setup wizard before access is granted.

---

## 🛡️ Frontend Session Guards

| Guard | Protected Routes | Behavior |
| :--- | :--- | :--- |
| `SessionGuard` | `/agreements`, `/templates`, `/settings/*`, `/dashboard` | Validates active JWT cookie; redirects unauthenticated users to `/login` |
| `GuestGuard` | `/login`, `/register`, `/forgot-password` | Redirects already-authenticated users to `/dashboard` |
| `RoleGuard` | `/settings/organisation`, `/settings/certificates` | Enforces `admin` or `owner` roles for privileged settings |

---

## 🔌 API Endpoints for Authentication

| Method | Endpoint | Description | Auth Required |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/v1/auth/register` | Register new user account | No |
| `POST` | `/api/v1/auth/verify-email` | Verify email address using token | No |
| `POST` | `/api/v1/auth/resend-verification` | Resend email verification link | No |
| `POST` | `/api/v1/auth/login` | Sign in with email and password | No |
| `POST` | `/api/v1/auth/login/mfa` | Complete two-step TOTP login challenge | No (MFA Ticket) |
| `POST` | `/api/v1/auth/logout` | Sign out and revoke session token | Yes |
| `POST` | `/api/v1/auth/forgot-password` | Request password reset email | No |
| `POST` | `/api/v1/auth/reset-password` | Reset password using token | No |
| `PUT` | `/api/v1/auth/profile` | Update user full name and timezone | Yes |
| `POST` | `/api/v1/auth/profile/verify-email-change` | Verify and apply primary email update | Yes |
| `POST` | `/api/v1/auth/mfa/setup` | Generate TOTP secret and QR code | Yes |
| `POST` | `/api/v1/auth/mfa/verify-setup` | Verify code, enable MFA, and receive backup codes | Yes |
| `POST` | `/api/v1/auth/mfa/disable` | Disable MFA (requires password confirmation) | Yes |
| `PUT` | `/api/v1/auth/session-settings` | Update organisation inactivity timeout | Yes (Admin) |

---

## 💡 Example: User Login & Response

```http
POST /api/v1/auth/login
Content-Type: application/json

{
  "email": "jane@acme.com",
  "password": "SecurePassword123!"
}
```

**Response (200 OK):**

```json
{
  "success": true,
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "user": {
      "id": "usr_94b8e21",
      "email": "jane@acme.com",
      "name": "Jane Doe",
      "role": "sender",
      "organisationId": "org_71a09d",
      "mfaEnabled": true
    }
  }
}
```

---

## 🧪 Testing & Verification Summary

| Test Suite | Scope | Status |
| :--- | :--- | :--- |
| `totp.test.ts` | Base32 decoding, RFC 6238 TOTP calculation, clock-skew, QR SVG rendering | Passed (9 tests) |
| `jwt.test.ts` | Web Crypto HMAC-SHA256 signing, verification, tamper rejection, expiration | Passed (5 tests) |
| `auth-validators.test.ts` | Zod schemas for login, register, profile, MFA, and enforcement | Passed (38 tests) |
| `auth-service.test.ts` | Service logic for auth, profile, session timeout, MFA, and enforcement | Passed (40 tests) |
| `auth.test.ts` | Hono API integration routes and cookie headers | Passed (35 tests) |\n