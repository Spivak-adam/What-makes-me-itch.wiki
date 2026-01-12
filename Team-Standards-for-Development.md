_Owners: Adam Spivak, Maddy Lazar | Last Updated 1-12-2026 | Status: Draft_

# Team Standards for Development

- This document defines how our team collaborates, writes code, reviews changes, tests features, and releases updates for What Makes Me Itch?. These standards are intentionally lightweight to support a small team while maintaining consistency, quality, and accountability.

## Team Communication Standards
- Primary channel:
  + GitHub Issues & Pull Requests (source of truth)
  + Discord
- Response expectations: TBD
- Meeting cadence: TBD
- Decision capture: [Decision Log (short design notes)](<Decision Log (short design notes)>) and/or [Architecture Decision Records (ADRs)](<Architecture Decision Records (ADRs)>)

## Coding Standards
- Languages & style guides: TBD
- Formatting: TBD
- Linting: TBD
- Commenting & documentation: TBD
- Static analysis: TBD

## Testing Plan & How to Run Tests
### What we test
- Unit tests: TBD
- Integration tests: TBD
- Manual checks / smoke tests: TBD

### Test data
- Seed data strategy: TBD
- Fixtures strategy: TBD
- Sensitive data policy: TBD

### How to run tests
```bash
# unit
TBD

# integration
TBD

# full suite
TBD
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