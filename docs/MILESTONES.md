# Nomad Presence V1 — Build Milestones

## Operating rule

Implement one milestone at a time.

A milestone is complete only when:

- its scope is implemented
- its acceptance criteria pass
- required tests pass
- documentation is updated
- the deployed or local result has been reviewed
- no future milestone was implemented without approval

## Milestone 0 — Repository foundation

### Objective

Create the clean open-source repository foundation.

### Scope

- Go module
- base folder structure
- README
- AGENTS.md
- docs
- MIT licence
- CONTRIBUTING.md
- SECURITY.md
- `.gitignore`
- `.env.example`
- basic application entry point
- health endpoint
- Dockerfile
- Railway configuration
- test command
- sample configuration

### Exclusions

- public design beyond a placeholder
- admin dashboard
- SQLite persistence
- Google integration
- SEO feature set

### Acceptance criteria

- `go test ./...` passes
- `go vet ./...` passes
- Docker image builds
- app listens on environment `PORT`
- `/healthz` returns success
- no secrets are committed
- repository instructions are accurate

## Milestone 1 — Public website prototype

### Objective

Create the first polished, responsive public website using sample configuration.

### Scope

- server-rendered public page
- default Nomad Professional-inspired theme
- header/navigation
- hero
- about
- services
- projects
- experience
- credentials
- documents
- booking CTA
- contact-form UI only
- social/custom links
- vCard download
- footer attribution
- responsive design
- accessibility foundation
- local static assets
- sample content

### Exclusions

- admin
- persistent editing
- Google Sheets submission
- GA4
- Search Console
- full SEO controls
- database
- Drive-link conversion UI

### Acceptance criteria

- mobile and desktop layout works
- navigation excludes empty/disabled sample sections where supported
- vCard downloads
- external links are safe
- footer is configuration-driven
- page remains usable without JavaScript
- accessibility smoke checks pass
- initial payload target is met or deviations documented
- Docker build succeeds
- tests pass

## Milestone 2 — Configuration model and persistence

### Objective

Create the versioned configuration model and persistent storage.

### Scope

- typed configuration structures
- Nomad Professional defaults
- sample initial data
- SQLite or approved small configuration store
- migrations
- configuration validation
- public rendering from persistent configuration
- JSON export
- safe JSON import foundation
- schema versioning

### Exclusions

- admin forms
- authentication UI
- contact relay
- analytics

### Acceptance criteria

- default configuration loads
- configuration persists across restart with volume
- migrations are tested
- invalid configuration rejected
- exports contain expected public configuration
- credentials/secrets excluded from exports
- tests pass

## Milestone 3 — Admin authentication and shell

### Objective

Protect and expose a private owner-only administration area.

### Scope

- `/nomad-admin`
- login
- logout
- password hashing
- secure sessions
- CSRF protection
- throttling
- admin navigation shell
- noindex/no-store
- profile overview
- preview link

### Exclusions

- all detailed editors
- Google integrations
- analytics

### Acceptance criteria

- unauthenticated access blocked
- login works
- logout works
- password not stored plaintext
- secure cookie settings verified
- repeated login attempts throttled
- CSRF protected
- admin not linked publicly
- tests pass

## Milestone 4 — Content administration

### Objective

Allow owner to manage all public content without editing code.

### Scope

- profile editor
- section visibility
- services CRUD
- projects CRUD
- experience CRUD
- credentials CRUD
- documents CRUD
- social/custom links CRUD
- booking URL
- contact details
- save/validation
- preview
- ordering controls where approved

### Exclusions

- drag-and-drop page builder
- arbitrary HTML
- arbitrary CSS
- multiple admins
- file uploads

### Acceptance criteria

- owner can configure complete public profile
- invalid values rejected
- empty sections hidden publicly
- changes persist
- public preview reflects changes
- no unsafe HTML injection
- tests pass

## Milestone 5 — Appearance configuration

### Objective

Make the one theme fully customisable without allowing unsafe styling.

### Scope

- editable semantic colour tokens
- HEX validation
- colour preview
- curated heading/body fonts
- font validation
- border-radius preset
- restore default theme
- removable footer attribution
- footer text/link configuration
- preview

### Exclusions

- arbitrary CSS editor
- theme marketplace
- additional full themes

### Acceptance criteria

- all supported colours update correctly
- invalid HEX rejected
- only approved fonts accepted
- selected font resources load efficiently
- footer can be removed
- default restoration works
- contrast warnings included if implemented
- tests pass

## Milestone 6 — Google Drive and external-link utilities

### Objective

Support owner-controlled public images and documents through links.

### Scope

- normal HTTPS image/document links
- common Google Drive sharing-link parsing
- file ID extraction
- preview/download-link generation
- client-side or safe link testing
- sharing-permission guidance
- image alt text
- document labels
- fallback behaviour

### Exclusions

- Drive API
- OAuth
- file upload
- file proxying
- storage on Railway

### Acceptance criteria

- common Drive links parse correctly
- unsafe schemes rejected
- normal HTTPS URLs supported
- no SSRF exposure
- public image/document rendering works
- owner receives clear permission warning
- tests pass

## Milestone 7 — Google Sheets enquiry relay

### Objective

Send visitor enquiries to an owner-controlled Google Sheet through Apps Script.

### Scope

- public form validation
- honeypot
- rate limiting
- body-size limit
- server-side Apps Script relay
- endpoint configuration
- timeout
- generic success/failure states
- optional shared secret
- sample Apps Script
- setup documentation
- standard Sheet columns

### Exclusions

- local CRM
- enquiry persistence
- email inbox
- Google Forms
- Google Sheets API credentials
- OAuth

### Acceptance criteria

- valid submission appends one row to test Sheet
- invalid submission rejected
- spam honeypot works
- rate limit works
- Apps Script endpoint absent from public HTML
- enquiry content not logged
- timeout handled
- duplicate behaviour documented
- tests pass

## Milestone 8 — SEO, GA4, and Search Console

### Objective

Provide professional discoverability and visitor measurement configuration.

### Scope

- title
- description
- canonical URL
- Open Graph
- social cards
- JSON-LD
- `robots.txt`
- `sitemap.xml`
- indexing toggle
- Search Console verification
- optional GA4 Measurement ID
- analytics disabled when empty
- privacy guidance

### Exclusions

- analytics dashboard
- SEO scoring tool
- keyword research
- ad integration

### Acceptance criteria

- metadata generated correctly
- public values escaped
- sitemap valid
- robots output respects indexing setting
- Search Console tag appears when configured
- GA4 tag appears only with valid ID
- no GA4 on admin pages
- structured data validates at a basic level
- tests pass

## Milestone 9 — Security and resource hardening

### Objective

Prepare the application for public open-source deployment.

### Scope

- security-header review
- CSP
- dependency review
- vulnerability scan where available
- container hardening
- non-root runtime
- graceful shutdown
- logging/privacy review
- caching
- compression
- static-asset cache headers
- memory/startup profiling
- Docker image reduction
- Railway serverless behaviour review

### Acceptance criteria

- security checklist passes
- no secrets found
- no PII in logs
- resource measurements documented
- app remains one service
- no background activity keeps it awake
- Docker image meets target or deviation documented
- active memory meets target or deviation documented
- tests pass

## Milestone 10 — Railway template and portability

### Objective

Package Nomad Presence for straightforward deployment.

### Scope

- Railway template configuration
- environment-variable descriptions
- persistent-volume instructions
- deploy button
- clean test deployment
- custom-domain guide
- generic Docker deployment guide
- portability notes
- uninstall/delete guidance

### Acceptance criteria

- fresh Railway deployment succeeds
- admin setup succeeds
- persistence survives restart
- required variables are clear
- template contains no creator secrets
- repository remains platform-portable
- free-plan wording is accurate and non-guaranteed

## Milestone 11 — Open-source release

### Objective

Publish a credible V1 release.

### Scope

- MIT licence
- complete README
- screenshots
- demo instance
- setup documentation
- Google Sheet/Apps Script guide
- security policy
- contribution guide
- issue templates if desired
- release notes
- version tag
- known limitations
- privacy/legal templates
- optional attribution wording

### Acceptance criteria

- a new user can follow documentation
- demo works
- repository contains no personal credentials
- licence is present
- security contact exists
- release archive builds
- Railway template link works
- known limitations are explicit

## Milestone 12 — Distribution assets

### Objective

Support adoption and visibility.

### Scope

- Nomad Professional launch article
- YouTube deployment script/outline
- LinkedIn launch post
- tutorial screenshots
- repository social preview image
- Railway marketplace copy
- affiliate disclosure language
- FAQ

This milestone may be handled outside the code repository.

## Deferred post-V1 ideas

- additional themes
- managed SaaS edition
- automated setup service
- custom-domain assistance
- premium theme pack
- multilingual support
- advanced Calendar API booking
- multiple administrators
- page analytics dashboard
- optional email notifications
- client onboarding module
- proposal room
- temporary professional handoff pages
