# User & Identity Management Guide

This comprehensive guide details the architecture, features, and user workflows for **User & Identity Management** in graphsign.ink, including Authentication, Profile Management, Secure Session & JWT Token Management, and Multi-Factor Authentication (TOTP) Enforcement.

---

## 🔒 Overview & Architecture

graphsign.ink implements a zero-trust, privacy-first identity architecture designed around security, auditability, and compliance.

- **Multi-Tenant Isolation**: PostgreSQL Row-Level Security (RLS) policies isolate organization users.
- **Crypto-grade Password Security**: Passwords are hashed using `scrypt` with unique cryptographic salts.
- **HMAC-SHA256 JWT Sessions**: State-of-the-art token-based session management running natively via Web Crypto API.
- **Full Audit Trail**: Every identity event (registration, login, profile update, MFA enablement, session logout) is written to an immutable append-only audit log with IP address and user-agent metadata.

---

## 🔑 Authentication & Registration

### 1. User Registration (`POST /api/v1/auth/register`)
- Registers a new user within the organisation.
- Password requirements: Minimum 8 characters, containing uppercase, lowercase, numbers, and special symbols.
- Automatically generates an email verification token (stored as SHA-256 hash).
- Sends a verification email containing a 24-hour expiration token link.

### 2. Email Verification (`POST /api/v1/auth/verify-email`)
- Verifies the user's account using the token received in the verification email.
- Activates the account status from `pending_verification` to `active`.
- Resend verification endpoint (`POST /api/v1/auth/resend-verification`) allows requesting a fresh token.

### 3. Sign In (`POST /api/v1/auth/login`)
- Authenticates credentials against `scrypt` hash.
- Evaluates Multi-Factor Authentication (MFA) requirements:
  - If MFA is enabled on user account: Returns `{ mfaRequired: true, mfaTicket }`.
  - If MFA is enforced by organisation policy for user's role: Returns `{ mfaSetupRequired: true, mfaTicket }`.
  - Otherwise: Issues signed JWT token in HttpOnly, Secure, `SameSite=Strict` cookie (`graphsign_session`).

### 4. Password Reset
- `POST /api/v1/auth/forgot-password`: Generates single-use 1-hour password reset token and dispatches reset email.
- `POST /api/v1/auth/reset-password`: Validates reset token and updates password hash.

---

## 👤 Profile & Email Change (INK-46)

Users can manage profile settings from the `/settings/profile` view:

- **Profile Updates (`PUT /api/v1/auth/profile`)**: Update full name and preferred timezone.
- **Primary Email Change Workflow**:
  1. User submits a new email address.
  2. The system stores the new address in `pendingEmail` and dispatches a verification token to the new address.
  3. User clicks the verification link (`POST /api/v1/auth/profile/verify-email-change`).
  4. The primary `email` is updated, `pendingEmail` is cleared, and an audit event (`user.email_changed`) is recorded.

---

## 🛡️ Secure Session & JWT Token Management (INK-43 & INK-47)

### 1. Web Crypto HMAC-SHA256 JWT Tokens
- Tokens are cryptographically signed using Web Crypto API (`crypto.subtle`).
- Token Payload includes: `sub` (userId), `orgId` (organisationId), `email`, `role`, `jti` (unique token identifier), `iat` (issued at), and `exp` (expires at).

### 2. Cookie & Transport Security
- Sessions are stored in HttpOnly, `Secure`, `SameSite=Strict` cookies (`graphsign_session`), preventing XSS access and CSRF attacks.
- Header fallback (`Authorization: Bearer <token>`) is supported for external API integrations.

### 3. Backend Invalidation & Token Revocation on Logout (`POST /api/v1/auth/logout`)
- Logging out immediately adds the JWT token's `jti` to the backend revoked token list.
- Expires the `graphsign_session` cookie (`Expires=Thu, 01 Jan 1970 00:00:00 GMT`).
- Subsequent requests using a revoked token signature are rejected with `401 Unauthorized`.

### 4. Tamper Detection & Expiry Validation
- Any modification to the JWT header, payload, or signature causes verification failure.
- Tampered or expired tokens trigger automatic sign-out and redirect to `/login?timeout=true`.

### 5. Organisation Session Timeout Controls
- Admins can configure automatic inactivity timeouts (e.g. 15, 30, 60 minutes) via `PUT /api/v1/auth/session-settings`.

---

## 📱 Multi-Factor Authentication (TOTP) & Enforcement (INK-44 & INK-45)

### 1. Authenticator App Compatibility
graphsign.ink fully supports standard RFC 6238 Time-Based One-Time Password (TOTP) authenticator applications:
- Google Authenticator
- Authy
- Microsoft Authenticator
- 1Password / Bitwarden / Apple Keychain

### 2. Personal MFA Setup (`/settings/security`)
1. **Initiate Setup (`POST /api/v1/auth/mfa/setup`)**: Generates 20-byte Base32 secret key, standard `otpauth://` URI, and SVG QR Code.
2. **Scan & Verify (`POST /api/v1/auth/mfa/verify-setup`)**: User enters 6-digit TOTP code. System validates code (with ±30s clock skew window), activates `mfaEnabled=true`, and issues 8 single-use emergency backup recovery codes.
3. **Disable MFA (`POST /api/v1/auth/mfa/disable`)**: Disables TOTP and clears secrets with audit log event (`user.mfa_disabled`).

### 3. Two-Step TOTP Sign In (`POST /api/v1/auth/login/mfa`)
When logging in with credentials on an MFA-enabled account, the user is prompted for a 6-digit verification code before receiving a session token.

### 4. Organisation & Role-Level MFA Enforcement
Admins can manage mandatory MFA policies under `/settings/security`:
- **Enforcement Toggle**: Enforce MFA across the organisation.
- **Target Role Selection**: Restrict enforcement to specific account roles (`Admins`, `Signers`, `Standard Users`).
- **Forced Setup at Sign-In**: Un-configured users matching enforced roles are blocked upon password login and presented with a forced MFA setup wizard before access is granted.

---

## 🧪 Testing & Verification Summary

| Test Suite | Scope | Status |
| :--- | :--- | :--- |
| `totp.test.ts` | Base32 decoding, RFC 6238 TOTP calculation, clock-skew, QR SVG rendering | Passed (9 tests) |
| `jwt.test.ts` | Web Crypto HMAC-SHA256 signing, verification, tamper rejection, expiration | Passed (5 tests) |
| `auth-validators.test.ts` | Zod schemas for login, register, profile, MFA, and enforcement | Passed (38 tests) |
| `auth-service.test.ts` | Service logic for auth, profile, session timeout, MFA, and enforcement | Passed (40 tests) |
| `auth.test.ts` | Hono API integration routes and cookie headers | Passed (35 tests) |
