# Contributing to Nomad Presence

Thank you for considering contributing to Nomad Presence.

## Before contributing

Read:

- `AGENTS.md`
- `docs/PRODUCT_REQUIREMENTS.md`
- `docs/TECHNICAL_ARCHITECTURE.md`
- `docs/UI_SPECIFICATION.md`
- `docs/SECURITY_REQUIREMENTS.md`
- `docs/MILESTONES.md`
- `docs/TESTING_CHECKLIST.md`

## Contribution principles

Contributions should preserve:

- lightweight resource use
- professional accessibility
- platform portability
- owner control
- privacy-conscious behaviour
- no mandatory AI
- no unnecessary infrastructure
- no visitor-facing Google Forms
- no political, religious, adult, gambling, deceptive, or illegal default content

## Development workflow

1. Open or select an issue.
2. Confirm the change belongs to the active milestone.
3. Fork the repository.
4. Create a focused branch.
5. Implement the smallest coherent change.
6. Add or update tests.
7. Update documentation.
8. Run formatting and tests.
9. Open a pull request with a clear summary.

## Required checks

Run:

```bash
gofmt -w .
go test ./...
go vet ./...
```

If Docker is present:

```bash
docker build -t nomad-presence:test .
```

## Pull request description

Include:

- problem
- proposed solution
- files changed
- tests run
- security implications
- resource implications
- screenshots for visual changes
- documentation changes
- known limitations

## Feature requests

Feature requests should explain:

- target user
- professional problem solved
- why cloud deployment adds value
- expected resource impact
- security/privacy impact
- why it belongs in core rather than a separate extension

## Attribution

The public footer attribution is optional and removable. Contributors must not introduce dark patterns or technical restrictions that prevent lawful removal under the MIT licence.
