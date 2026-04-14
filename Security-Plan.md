# Security Plan

This document defines the security approach for the PlayLocal project, aligned with the current codebase. It covers identity management, data protection, infrastructure security, API security, logging, and third-party risk.

---

## 1. Identity & Access Management

### Authentication

- **Method:** Stateless JWT (single access token). No OAuth2; no refresh tokens.
- **Identity providers:** Email/password only (no Google or other social login).
- **Password policy:** Minimum 8 characters (enforced via `@Size(min = 8)` on `AuthDto.RegisterRequest`); hashed with **BCrypt** (Spring Security `BCryptPasswordEncoder`).
- **MFA:** Not implemented.
- **Sessions:** Stateless. One JWT per login/register; client sends `Authorization: Bearer <token>`. Logout is client-side only (client discards the token); no server-side revocation or token blacklist.

### Authorization

- **Model:** Role-Based Access Control (RBAC) plus resource-level checks.
- **Roles (database):** `user`, `moderator`, `admin`. “Organizer” is not a role—it denotes the creator of a game (`Game.createdBy`); organizer-only actions (e.g. cancel game, confirm attendance) are enforced in service layer by comparing the authenticated user to the game’s creator.
- **Enforcement:** Spring Security `SecurityFilterChain` for endpoint-level auth; `@PreAuthorize("hasAnyRole('MODERATOR', 'ADMIN')")` on moderator/admin endpoints (e.g. report handling); service-layer checks for organizer-only operations.
- **Scope:** Protected endpoints require authentication; public routes include `/api/v1/auth/register`, `/api/v1/auth/login`, `/api/v1/auth/logout`, `/api/v1/health`, `GET /api/v1/games/**` (discovery), and `GET /api/v1/games/*/roster`. All other `/api/v1/**` and `/ws/**` are subject to security config.

### Token Management

- **Signing:** JWT signed with **HMAC-SHA256** (symmetric key from `jwt.secret`). Not RS256.
- **Expiry:** Configurable via `JWT_EXPIRATION` (ms); default 24 hours (86400000 ms).
- **Storage:** Client stores the token in **localStorage** (key `playlocal_token`). Not HTTP-only cookies.
- **Revocation:** None server-side. On “logout,” client clears the token; password change or role updates do not invalidate existing JWTs until they expire.

---

## 2. Data Protection

### Encryption

- **At rest:** Relies on database and file-storage encryption as provided by the hosting/cloud provider (e.g. managed Postgres, S3).
- **In transit:** HTTPS enforced in production; TLS configuration is deployment-specific.
- **Sensitive data:** Passwords are not stored; only BCrypt hashes are persisted. No application-level field encryption for other sensitive data in the current codebase.

### Key Management

- **JWT secret:** Provided via `JWT_SECRET` (env); must be at least 32 characters in production. Stored in environment/config, not in code.

  #### Production Startup Safeguard (US-FB-4)

  `JwtSecretValidator` (`@Profile("prod")`) runs at startup via `@PostConstruct` and **rejects** startup with an `IllegalStateException` if `JWT_SECRET` is:

  - null or blank, **or**
  - equal to a known default placeholder value.

  Known forbidden defaults (matched exactly):
  - `your-256-bit-secret-key-change-in-production-minimum-32-chars` (from `application.yml`)
  - `development-secret-key-change-in-production-min-32-chars` (from `docker-compose.yml`)

  This validator is **only active under the `prod` profile**; local and Docker dev environments are unaffected and may use the built-in placeholder. See `application-prod.yml` for the production binding (`${JWT_SECRET}`, no fallback).

  To generate a suitable secret:
  ```sh
  openssl rand -base64 48
  ```

- **Database and S3:** Credentials and keys via environment variables; rotation and access control are deployment/infrastructure concerns.

---

## 3. Logging & Monitoring

- **Logged events:** Application and security logging levels are set in `application.yml` / `application-prod.yml` (e.g. `com.backend.playlocal`, `org.springframework.security`). No dedicated audit log for auth or data-change events in the current implementation.
- **Retention:** Handled by the logging/monitoring stack (not defined in code).
- **Monitoring:** Production exposes `/actuator/health` only; no broader actuator exposure in prod.
- **Incident response:** To be defined at operational level; not implemented in application code.

---

## 4. Infrastructure Security

- **Platform:** Backend is run on a generic host (e.g. Render); production DB and secrets are env-driven. No GCP-specific code in the repo; S3-compatible storage (e.g. AWS S3) is used for uploads.
- **Network:** CORS is explicitly configured in `CorsConfig` (allowed origins include localhost and Netlify frontends; credentials and `Authorization` header allowed). Firewalls and DDoS protection are deployment/infrastructure responsibilities.
- **Secrets:** Database URL, JWT secret, and S3 credentials come from environment variables, not from code.

---

## 5. API Security

- **Auth:** JWT required for protected endpoints. Token is read from `Authorization: Bearer <token>` by `JwtAuthenticationFilter`.
- **Validation:** Server-side input validation via Jakarta Bean Validation (`@Valid`, `@NotBlank`, `@Email`, `@Size`, `@Min`, `@Max`) on DTOs (e.g. `AuthDto`, `GameDto`, `UserDto`).
- **Protection:** CSRF disabled (stateless API); SQL via JPA/Hibernate (parameterized); XSS/CSRF mitigations are frontend and deployment concerns.
- **Rate limiting:** **Report** rate limit is implemented (per-hour cap in `ReportService`, config via `rate-limit.report`). **Login** and **general** limits are defined in `RateLimitConfig` and `application.yml` but are not yet enforced in filters or auth flow.
- **Responses:** Exceptions are centralized in `GlobalExceptionHandler`; auth failures return 401; rate limit (e.g. report) returns 429. Sensitive details should not be exposed in error payloads (review handler and logging).

---

## 6. Third-Party & Dependency Security

- **Dependencies:** Managed by Maven (backend) and npm (frontend). No automated vulnerability scanning or version-pinning strategy is visible in the repo; recommended to add dependency checks and pin critical versions.
- **Third-party services:** Backend integrates with Postgres, S3-compatible storage, and (in dev) MinIO. Security review and least-privilege IAM for these services are recommended at deployment.
- **Vulnerability management:** No in-repo process; prioritized patching for critical/high issues should be part of operational procedures.


## 7. Authentication Security Enhancements (Release 3)

To strengthen account security and address current gaps in credential management, the following authentication enhancements will be implemented in the current iteration:

- **Password Recovery (Email-Based: Brevo API):**
Introduce a secure reset flow using short-lived, single-use tokens. Tokens will be randomly generated, stored as hashes, and validated before allowing password updates. Responses will be generic to prevent account enumeration, and requests will be rate-limited.

- **Password Change (Authenticated Users):**
Add a protected endpoint requiring the current password before allowing updates. New passwords must meet policy requirements and will be hashed using BCrypt. Optional improvements include session invalidation and notification emails.

- **Multi-Factor Authentication (TOTP):**
Implement Time-Based One-Time Password (TOTP) MFA using email authentication Brevo API. Users will enable MFA via QR code setup and verify with a 6-digit code. Login flow will be extended to require MFA verification before issuing JWTs when enabled.

- **API & Security Adjustments:**
New endpoints will be added for password reset, password change, and MFA. Rate limiting will be applied to sensitive endpoints (login, reset, MFA verification). Input validation will follow existing Bean Validation standards. We also added Swagger UI and and ReCaptcha to prevent bots to attack our system