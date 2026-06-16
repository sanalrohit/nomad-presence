# Codex Project Instructions

This repository contains **Nomad Presence**, a lightweight, open-source professional website kit for budding freelancers and independent professionals.

## Required reading

Before making changes, read:

- `docs/PRODUCT_REQUIREMENTS.md`
- `docs/TECHNICAL_ARCHITECTURE.md`
- `docs/UI_SPECIFICATION.md`
- `docs/SECURITY_REQUIREMENTS.md`
- `docs/MILESTONES.md`
- `docs/TESTING_CHECKLIST.md`

These documents are the source of truth. When a task prompt conflicts with them, stop and report the conflict unless the prompt explicitly states that the relevant specification has been updated.

## Mandatory technical constraints

- Use **Go** for the backend.
- Use server-rendered HTML templates.
- Use semantic HTML5.
- Use lightweight custom CSS.
- Use minimal vanilla JavaScript only where necessary.
- Keep the application as **one deployable service**.
- Use SQLite only for small configuration data if persistence is required.
- Use no separate PostgreSQL, MySQL, Redis, MongoDB, or external database service.
- Do not introduce React, Next.js, Vue, Angular, Svelte, or another SPA framework.
- Do not introduce n8n, AI APIs, local AI models, queues, or background workers.
- Do not store visitor enquiries permanently on Railway.
- Do not store user-uploaded files on Railway.
- Store only configuration, URLs, password hashes, sessions where needed, and minimal operational data.
- Optimise for Railway's Free-plan constraints and light personal traffic.
- Keep startup time, memory use, Docker image size, and page payload small.
- Never commit credentials, production URLs, passwords, tokens, real Google Apps Script endpoints, or personal information.
- Do not implement a future milestone unless explicitly requested.

## Product constraints

- The public site must not display Google Forms, Google Sheets, or other visitor-facing Google branding.
- Google Drive is used through owner-supplied public links.
- Contact enquiries are sent to an owner-controlled Google Apps Script web-app endpoint that writes to Google Sheets.
- Calendar integration is initially a configurable external booking URL.
- Google Analytics 4 is integrated through an optional Measurement ID.
- Google Search Console verification is integrated through an optional verification token.
- The admin page is not linked publicly and must be authenticated.
- “Powered by Nomad Professional” is enabled by default but removable by the owner.
- The default visual design uses Nomad Professional-inspired colours but must be fully editable through the admin configuration.
- Version 1 starts with one polished theme.

## Coding expectations

- Follow idiomatic Go.
- Keep packages focused and avoid unnecessary abstractions.
- Prefer the standard library where practical.
- Validate and sanitise all user-controlled input.
- Add unit tests for business logic and security-sensitive behaviour.
- Add integration or handler tests where practical.
- Keep public routes fast and cacheable where appropriate.
- Document all environment variables.
- Ensure Docker and Railway deployments use environment variables safely.
- Preserve backwards compatibility with saved configuration where practical.

## Required checks before completing a task

Run and report:

1. `gofmt`
2. `go test ./...`
3. `go vet ./...`
4. application build
5. Docker build, when Docker is present
6. any repository-specific test or lint command

## Completion report

At the end of each task, provide:

- a concise implementation summary
- files created or modified
- commands run
- test results
- known limitations
- security implications
- estimated resource implications
- confirmation that excluded features were not introduced
- suggested next task, without implementing it
