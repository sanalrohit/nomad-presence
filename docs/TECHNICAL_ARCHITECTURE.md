# Nomad Presence V1 — Technical Architecture

## 1. Architecture objective

Build a small, secure, maintainable, server-rendered application suitable for:

- public GitHub distribution
- one-click Railway template deployment
- light personal professional-site traffic
- operation within low-cost or free hosting limits
- portability to other container-compatible platforms

The architecture must prioritise simplicity, startup speed, low memory, and a small maintenance surface.

## 2. High-level architecture

```text
Public visitor
       |
       v
Nomad Presence Go application
  - server-rendered public pages
  - static assets
  - private admin
  - configuration storage
  - contact-form validation and relay
       |
       +--> Public Drive/document URLs
       |
       +--> Owner's Google Apps Script endpoint
                |
                v
            Google Sheet

Owner
  |
  +--> /nomad-admin
  +--> edits configuration
  +--> uses Google Drive directly
  +--> opens Google Sheet directly
  +--> manages Calendar/booking directly
  +--> views GA4/Search Console directly
```

## 3. Technology decisions

### Backend

- Language: Go
- HTTP server: Go standard library or a minimal router
- Templates: `html/template`
- Configuration persistence: SQLite or a small local configuration store
- Password hashing: a proven password-hashing implementation such as Argon2id or bcrypt
- Sessions: signed, secure cookies or minimal server-side session storage
- Logging: structured, privacy-conscious logging
- Tests: Go standard testing tools

### Frontend

- Server-rendered HTML
- Semantic HTML5
- Custom CSS
- Minimal vanilla JavaScript
- No SPA framework
- No runtime dependency on Node.js in production unless build tooling is strictly necessary
- Prefer no frontend build system for V1

### Persistence

Store only:

- site configuration
- repeatable content entries
- theme values
- URLs
- password hash
- session-related data if required
- schema version
- minimal application metadata

Do not store:

- contact-form submissions
- visitor profiles
- user-uploaded files
- Drive files
- résumé files
- analytics events
- calendar data

### External services

- Google Drive: public links only
- Google Sheets: through owner-created Google Apps Script web-app endpoint
- Google Calendar: external scheduling link
- Google Analytics 4: optional tag
- Google Search Console: optional verification token

## 4. Deployment model

### Primary deployment

One Docker container running one Go application service.

### Railway

- One service
- Optional small persistent volume for SQLite/configuration
- Serverless sleeping enabled where suitable
- No managed database service
- No worker service
- No Redis
- No scheduled job
- No internal network dependency

### Other platforms

The container should remain portable to:

- Render
- Fly.io
- Docker-compatible VPS
- other container platforms

Static-only platforms are not the primary target because V1 includes a private admin and server-side form relay.

## 5. Suggested repository structure

```text
nomad-presence/
├── cmd/
│   └── server/
│       └── main.go
├── internal/
│   ├── auth/
│   │   ├── password.go
│   │   ├── session.go
│   │   └── middleware.go
│   ├── config/
│   │   ├── defaults.go
│   │   ├── validation.go
│   │   └── backup.go
│   ├── handlers/
│   │   ├── public.go
│   │   ├── admin.go
│   │   ├── contact.go
│   │   ├── seo.go
│   │   └── health.go
│   ├── models/
│   │   ├── site.go
│   │   ├── content.go
│   │   └── links.go
│   ├── storage/
│   │   ├── sqlite.go
│   │   └── migrations.go
│   ├── integrations/
│   │   ├── apps_script.go
│   │   ├── drive_links.go
│   │   └── analytics.go
│   └── web/
│       └── viewmodels.go
├── web/
│   ├── templates/
│   │   ├── layouts/
│   │   ├── public/
│   │   └── admin/
│   └── static/
│       ├── css/
│       ├── js/
│       ├── icons/
│       └── images/
├── scripts/
│   └── google-sheets-apps-script.js
├── docs/
├── tests/
├── data/
│   └── .gitkeep
├── Dockerfile
├── railway.json
├── go.mod
├── go.sum
├── README.md
├── AGENTS.md
├── LICENSE
├── CONTRIBUTING.md
├── SECURITY.md
├── .env.example
└── .gitignore
```

The exact structure may be simplified if a smaller organisation is clearer.

## 6. Routing

### Public routes

- `GET /` — professional profile
- `POST /contact` — contact-form relay
- `GET /vcard` — vCard download
- `GET /robots.txt`
- `GET /sitemap.xml`
- `GET /healthz`
- `GET /assets/...`

Optional:

- `GET /privacy`
- `GET /terms`

### Admin routes

- `GET /nomad-admin`
- `POST /nomad-admin/login`
- `POST /nomad-admin/logout`
- `GET /nomad-admin/dashboard`
- `GET|POST /nomad-admin/profile`
- `GET|POST /nomad-admin/services`
- `GET|POST /nomad-admin/projects`
- `GET|POST /nomad-admin/documents`
- `GET|POST /nomad-admin/social`
- `GET|POST /nomad-admin/contact-settings`
- `GET|POST /nomad-admin/appearance`
- `GET|POST /nomad-admin/seo`
- `GET /nomad-admin/preview`
- `GET /nomad-admin/export`
- `POST /nomad-admin/import`

Route names can be refined, but public and admin responsibilities must stay separated.

## 7. Configuration model

Suggested top-level configuration:

```json
{
  "schema_version": 1,
  "profile": {},
  "theme": {},
  "sections": {},
  "services": [],
  "projects": [],
  "experience": [],
  "credentials": [],
  "documents": [],
  "social_links": [],
  "contact": {},
  "booking": {},
  "seo": {},
  "analytics": {},
  "footer": {}
}
```

### Configuration storage

Preferred approach:

- SQLite with a versioned schema
- transactions for updates
- migrations
- export to JSON
- validated import from JSON

Alternative:

- one validated JSON file on a persistent volume

SQLite is preferred if repeatable content management becomes cumbersome in a single JSON file.

## 8. Environment variables

Minimum suggested variables:

- `PORT`
- `APP_BASE_URL`
- `ADMIN_USERNAME`
- `ADMIN_PASSWORD_HASH` or a secure setup mechanism
- `SESSION_SECRET`
- `DATA_PATH`
- `LOG_LEVEL`
- `TRUST_PROXY`
- `CONTACT_RELAY_TIMEOUT_SECONDS`
- `CONTACT_RATE_LIMIT`
- `CONFIG_ENCRYPTION_KEY`, only if sensitive values require encryption

Do not require the Apps Script endpoint as an environment variable if it is configurable in admin.

`.env.example` must contain placeholders only.

## 9. Authentication architecture

### Requirements

- One owner/admin in V1
- Password hash, never plaintext
- Secure session cookie
- HTTP-only
- SameSite protection
- Secure flag in production
- Session expiration
- Login throttling
- Generic login error messages
- Logout invalidation
- CSRF protection for state-changing admin requests

### First-run options

Preferred options:

1. Deployment variables provide username and a pre-generated password hash.
2. A one-time setup token allows secure creation of the first password.
3. Plaintext deployment password may be accepted only if immediately hashed and never stored after first startup.

Do not commit a universal default password.

## 10. Contact-form relay

### Flow

```text
Browser
  -> POST /contact
  -> validate fields
  -> check honeypot
  -> enforce body-size limit
  -> rate limit
  -> sanitise/normalise values
  -> send JSON or form data to configured Apps Script URL
  -> return generic success/failure response
```

### Railway persistence

Do not write full enquiry payloads to disk or database.

Logs must not contain full messages, phone numbers, email addresses, or Apps Script endpoint secrets.

### Apps Script mapping

Recommended ordered values:

1. Timestamp
2. Name
3. Email
4. Phone
5. Subject
6. Enquiry Type
7. Message
8. Source Page

The script may validate a shared secret if configured.

## 11. Google Drive link handling

V1 does not authenticate to Google Drive.

Functions may:

- recognise common Drive sharing URL formats
- extract file ID
- generate a preview URL
- generate a download URL
- preserve original URL
- validate scheme and host
- reject unsafe schemes
- warn that the user must set “Anyone with the link”

The application must also support normal HTTPS URLs.

Never promise that Drive is a high-volume CDN.

## 12. SEO architecture

Dynamic outputs generated from configuration:

- page title
- description
- canonical URL
- Open Graph tags
- social card tags
- JSON-LD
- `robots.txt`
- `sitemap.xml`
- Search Console verification meta tag

Ensure content is escaped through Go templates.

## 13. GA4 architecture

- Validate Measurement ID format.
- Add GA4 tag only when configured.
- Do not load analytics in admin pages unless specifically required.
- No internal analytics dashboard in V1.
- Consider a configurable consent mode or disable-by-default approach for jurisdictions requiring consent.

## 14. Static assets and performance

- Bundle core CSS and JS with the application.
- Use cache-control headers for versioned static assets.
- Avoid large icon libraries.
- Prefer inline SVG icons or a small local icon set.
- Lazy-load noncritical images.
- Set image dimensions to reduce layout shift.
- External user images should not be proxied through Railway by default.
- Use gzip or Brotli if supported by the server or platform.
- Public page should be renderable without JavaScript except for progressive enhancements.

## 15. Railway Free-plan design

The app should:

- sleep when idle where Railway supports it
- perform no periodic outbound activity
- avoid background goroutines that keep it active unnecessarily
- avoid polling
- avoid persistent WebSocket connections
- avoid proxying large Drive downloads
- avoid storing images
- keep SQLite small
- use one service
- have a health endpoint with minimal work
- start quickly

## 16. Resource targets

Preferred targets:

- Active RAM: below 100 MB
- Idle RAM: as low as practical
- Docker image: below 100 MB
- Configuration storage: below 20 MB
- Public initial HTML/CSS/JS payload: below 1 MB excluding user-hosted images
- Typical request response time after warm start: below 300 ms
- No background CPU use when idle

Measure rather than assume before making public hosting-cost claims.

## 17. Error handling

Public errors:

- friendly and generic
- no stack traces
- no internal URLs
- no endpoint secrets

Admin errors:

- actionable but do not reveal sensitive information
- invalid fields highlighted
- imported configuration errors listed clearly

Operational errors:

- structured logs
- request ID where practical
- no PII in logs
- health check remains lightweight

## 18. Data migration and compatibility

- Store schema version.
- Add migrations for future configuration changes.
- Exported configuration includes version.
- Import validates version.
- Refuse incompatible imports safely.
- Preserve unknown future fields only if doing so is safe and deliberate.

## 19. Build and release

Required:

- reproducible Go build
- multi-stage Docker build
- minimal runtime image
- non-root container user where practical
- health check
- graceful shutdown
- correct handling of Railway `PORT`
- documented persistent volume path
- tagged GitHub releases
- changelog or release notes

## 20. Prohibited architecture changes without approval

Do not introduce:

- SPA frameworks
- external database services
- Redis
- job queues
- n8n
- background workers
- AI services
- OAuth
- file uploads
- object storage
- analytics database
- plugin marketplace
- arbitrary user code
- arbitrary custom CSS execution
