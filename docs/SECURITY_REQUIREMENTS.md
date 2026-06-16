# Nomad Presence V1 — Security Requirements

## 1. Security objective

Protect:

- owner administration
- configuration integrity
- contact-form availability
- Apps Script endpoint confidentiality where possible
- visitor data in transit
- deployment secrets
- repository users from unsafe defaults

Nomad Presence is a lightweight personal-site application, but it is internet-facing and must not rely on obscurity.

## 2. Threat model

Primary threats:

- brute-force admin login
- credential stuffing
- session theft
- CSRF against admin actions
- stored or reflected XSS
- HTML/template injection
- malicious URLs
- spam contact submissions
- oversized request bodies
- denial of service within free hosting limits
- leakage of Apps Script endpoint
- sensitive data in logs
- insecure imported configuration
- path traversal
- unsafe redirects
- supply-chain vulnerabilities
- accidental secret commits
- public indexing of admin pages
- weak deployment defaults

Out of scope for V1:

- enterprise multi-user access control
- regulated data processing
- secure confidential document storage
- payment-card data
- medical records
- legal document vaults

## 3. Authentication

Requirements:

- one administrator in V1
- no universal default credentials
- password must never be stored in plaintext
- use Argon2id or bcrypt
- enforce a sensible minimum password length
- compare password hashes using safe library functions
- generic login-failure message
- throttle repeated login attempts
- session expiration
- logout invalidation
- no credentials in URLs
- no password in logs
- no password echoed in admin forms

## 4. Initial setup

Acceptable patterns:

1. Admin username and password hash supplied as deployment variables.
2. One-time setup secret used to create admin credentials.
3. Plaintext environment password read once, hashed, and then removed from persistent configuration where platform behaviour permits.

Do not:

- ship `admin/admin`
- show a default password in README
- store a plaintext password in SQLite
- create an unauthenticated first-run setup endpoint without a strong setup secret

## 5. Sessions

- Use cryptographically strong session secrets.
- Use HTTP-only cookies.
- Use `Secure` in production.
- Use `SameSite=Lax` or stronger where compatible.
- Regenerate session after login.
- Set explicit expiration.
- Avoid storing sensitive content in client-readable cookies.
- Invalidate session on logout.
- Prevent session fixation.
- Do not expose session tokens in logs.

## 6. CSRF

All state-changing admin requests require CSRF protection.

Contact form:

- CSRF may not be practical for public anonymous access
- use origin checks where appropriate
- use rate limiting
- use honeypot
- use request-size limits
- validate content type

## 7. Admin route

Default `/nomad-admin`:

- not linked publicly
- includes `noindex, nofollow`
- protected by authentication
- rate limited
- not treated as secure merely because it is hidden

Do not disclose whether a username exists.

## 8. Input validation

Validate:

- lengths
- required values
- URLs
- HEX colours
- font choices
- analytics ID
- Search Console token
- email format
- phone field length
- repeated-item count
- imported JSON schema
- file/link type labels
- canonical URL
- route-safe values

Reject:

- `javascript:` URLs
- `data:` URLs unless explicitly and safely supported
- embedded scripts
- arbitrary HTML
- arbitrary CSS
- unsupported font URLs
- control characters where inappropriate
- oversized payloads

## 9. Output encoding

- Use Go `html/template`.
- Do not mark user input as trusted HTML.
- Do not use `template.HTML` for configurable fields unless reviewed and strictly generated internally.
- Escape JSON-LD values safely.
- Escape attributes.
- Sanitize externally supplied URLs.
- Use `rel="noopener noreferrer"` for external links opening in a new tab.

## 10. Content Security Policy

Add a reasonable CSP compatible with:

- own static assets
- selected Google Fonts domains
- optional Google Analytics domains
- configured external images

Avoid broad `unsafe-inline` and `unsafe-eval` where possible.

Because users can supply external image URLs, document any CSP trade-offs.

## 11. Contact form

Requirements:

- maximum body size
- per-IP or equivalent rate limiting
- honeypot field
- input length limits
- email validation
- timeout when calling Apps Script
- no automatic retries that can duplicate rows excessively
- generic success/failure response
- no full enquiry logging
- no local enquiry persistence
- no open proxy behaviour
- only send to configured allowed Apps Script HTTPS endpoint
- validate endpoint host/path format where practical

Optional:

- shared secret sent to Apps Script
- simple challenge or CAPTCHA later if spam becomes material

## 12. Apps Script endpoint

The endpoint may be visible in server configuration but must not be exposed to visitors.

Recommendations:

- store endpoint server-side
- do not include it in public HTML or JavaScript
- use Railway relay rather than direct browser submission
- optionally include a shared secret header or request value
- Apps Script validates expected fields and secret
- Apps Script ignores unexpected fields
- Apps Script uses a fixed Sheet owned by deployer

Document that a public Apps Script web app is an internet-accessible endpoint and should be protected against abuse.

## 13. Google Drive links

- Require HTTPS.
- Allow known Drive URL formats.
- Do not request Drive credentials.
- Do not claim confidentiality for “Anyone with the link” files.
- Warn owners not to publish sensitive documents.
- Do not proxy large files through Railway by default.
- Do not log full signed URLs if they contain sensitive query parameters.

## 14. URL security

For configurable links:

- require `https`, `mailto`, `tel`, or approved scheme
- normalise URLs
- reject script schemes
- prevent header injection
- prevent open redirects
- validate booking link
- validate social links
- do not fetch arbitrary URLs server-side except explicitly controlled link tests with SSRF protections

If implementing a “test URL” server request:

- block private IP ranges
- block localhost
- block metadata endpoints
- enforce timeout
- limit redirects
- restrict schemes
- consider omitting server-side fetch entirely in V1

## 15. SSRF

Avoid server-side fetching of owner-provided URLs whenever possible.

If Drive-link conversion can be done without fetching, do so.

Do not download remote images or documents into Railway.

## 16. Configuration storage

- Use restrictive file permissions.
- Use SQLite transactions.
- Validate before saving.
- Avoid storing secrets in exported backups.
- If Apps Script endpoint is exported, warn the owner and optionally redact it.
- Include schema version.
- Keep backups free of password hashes and session secrets by default.
- Do not expose database file through static routes.

## 17. Configuration import

- Strict JSON size limit
- Parse into typed structures
- Validate schema
- Reject unknown dangerous fields where appropriate
- Never execute imported code
- Never accept embedded HTML, CSS, or JavaScript
- Do not overwrite credentials from a normal content backup
- Require explicit confirmation before applying

## 18. Logs and privacy

Do not log:

- passwords
- password hashes
- session cookies
- Apps Script secret
- full Apps Script URL if considered sensitive
- contact messages
- visitor email or phone
- imported configuration contents
- authentication secrets

Logs may include:

- timestamp
- route
- status
- duration
- request ID
- anonymised or truncated network information if needed
- generic failure reason

## 19. Headers

Recommended headers:

- `Content-Security-Policy`
- `X-Content-Type-Options: nosniff`
- `Referrer-Policy`
- `Permissions-Policy`
- `Strict-Transport-Security` when correctly behind HTTPS
- frame protection through CSP `frame-ancestors`
- secure cache controls for admin pages

## 20. Admin caching

Admin pages and authenticated responses:

- `Cache-Control: no-store`
- no sensitive data in browser cache where avoidable

Public pages may use caching.

## 21. Secrets

Secrets belong in hosting environment variables.

Repository must include:

- `.env.example`
- no real `.env`
- `.gitignore`
- secret-scanning guidance
- documented rotation procedure

Required secret strength:

- session secret generated cryptographically
- setup secret generated cryptographically
- no human-readable example used in production

## 22. Dependencies

- minimise dependencies
- pin versions where appropriate
- use Go module checksums
- review dependency licences
- run vulnerability checks where available
- avoid abandoned packages
- prefer standard library

## 23. Container security

- multi-stage build
- minimal runtime image
- run as non-root where practical
- no compiler/toolchain in runtime image
- read-only filesystem where compatible, except data volume
- writable path limited to configured data directory
- no unnecessary ports
- graceful shutdown
- health endpoint does not expose internals

## 24. Railway/proxy handling

- Trust forwarded headers only when configured for the hosting environment.
- Prevent spoofed client IP logic.
- Correctly detect HTTPS behind proxy.
- Bind to Railway-provided `PORT`.
- Do not expose debug mode.
- Do not expose pprof publicly.

## 25. Analytics and privacy

- GA4 disabled when no Measurement ID is configured.
- No hidden tracking.
- Document consent requirements.
- Do not load analytics on private admin pages.
- Search Console token is output only in required meta tag.
- Provide a privacy-policy placeholder.

## 26. Security documentation

Repository should include:

- `SECURITY.md`
- supported versions
- private vulnerability reporting method
- responsible disclosure expectations
- no public posting of active exploit details before remediation

## 27. Security acceptance criteria

Before release:

- authentication tests pass
- unauthenticated admin access is blocked
- password is hashed
- session cookie flags verified
- CSRF tests exist
- XSS payloads render escaped
- malicious URLs rejected
- contact-form rate limiting works
- oversized body rejected
- Apps Script endpoint absent from public HTML
- imported configuration validated
- secrets absent from repository history
- container runs without root if practical
- security headers present
- admin pages are noindex and no-store
