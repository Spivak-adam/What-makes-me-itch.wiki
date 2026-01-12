_Owners: Adam Spivak, Maddy Lazar | Last Updated 1-12-2026 | Status: Draft_

# Team Standards for Development

- This document defines how our team collaborates, writes code, reviews changes, tests features, and releases updates for "What Makes Me Itch?" These standards are intentionally lightweight to support a small team while maintaining consistency, quality, and accountability.

## Team Communication Standards
- Primary channel:
  + GitHub Issues & Pull Requests (source of truth)
  + Discord
- Response expectations:
  + Github issue / PR comments: within 24 hours
  + Blocking issues: same day when possible
- Meeting cadence:
  + Weekly async check-in via GitHub issues or notes
  + Ad-hoc sync meetings as needed for design or blocks
- Decision capture: 
  + [Architecture Decision Records (ADRs)](https://github.com/Spivak-adam/What-makes-me-itch/wiki/Architecture-Decision-Records-(ADRs))

## Coding Standards
- Languages & style guides: 
  + Flutter (Dart):
  + Backend (Flask)
- Formatting:
  + Dart: dart format
  + Python: black
- Linting: 
  + Flutter: flutter analyze
  + Python: flake8
- Commenting & documentation: 
  + Public functions and services require doc comments
  + Complex logic must include inline explanations
  + README and Wiki updated when behavior changes
- Static analysis: 
  + Use built-in language analyzers
  + Fix warnings before merging to main

## Testing Plan & How to Run Tests
### What we test
- Unit tests: 
  + Backend API logic
  + Data transforming utilities
- Integration tests:
  + Flutter - API communication
  + Backend database interactions
  + AI endpoint responses
- Manual checks / smoke tests: 
  + Login & authentication
  + Chat with AI
  + Add / edit / delete allergy entires
  + Export report

### Test data
- Seed data strategy: 
  + Local development uses seeded demo users and allergies
- Fixtures strategy: 
  + Mock AI responses for deterministic tests
  + Mock database entries for backend tests
- Sensitive data policy: 
  + No real personal or health data in test environments
  + API keys stored only in .env files (never committed)

### How to run tests
```bash
# Flutter unit & widget tests
flutter test

# Backend unit tests (Python)
pytest

# Full test suite
flutter test && pytest
```

## Branching & Release
- Branch model (e.g., trunk-based or GitFlow): TBD
- Branch naming: TBD
- Versioning/tagging: TBD
- Release checklist:
  - [ ] Build
  - [ ] Lint/format
  - [ ] Test suite
  - [ ] Demo script updated
  - [ ] Release notes updated

## Coding Review
- PR required: TBD
- Required approvals: TBD
- Review checklist: correctness, tests, security, maintainability
- When pair-programming is used: TBD

## CI/CD
- Pipeline triggers: TBD
- Stages: build → lint → test → package → deploy (if any)
- Environments: dev/staging/prod (if any)
- Ownership: TBD