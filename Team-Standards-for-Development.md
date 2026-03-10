_Owners: Adam Spivak, Maddy Lazar | Last Updated 1-12-2026 | Status: Draft_

# Team Standards for Development

This document defines how our team collaborates, writes code, reviews changes, tests features, and releases updates for **"What Makes Me Itch?"**. These standards are intentionally lightweight to support a small team while maintaining consistency, quality, and accountability.

---

# Team Communication Standards

### Primary communication channels
- **GitHub Issues & Pull Requests** – primary source of truth for development tasks and technical discussion
- **Discord** – quick communication and coordination

### Response expectations
- GitHub Issues / PR comments: within **24 hours**
- Blocking issues: **same day when possible**

### Meeting cadence
- Weekly asynchronous progress updates via GitHub
- Ad-hoc sync meetings when needed to resolve design questions or blockers

### Decision capture
Important technical decisions are recorded in:

- [Architecture Decision Records (ADRs)](https://github.com/Spivak-adam/What-makes-me-itch/wiki/Architecture-Decision-Records-(ADRs))

---

# Coding Standards

### Languages & frameworks
- **Frontend:** Flutter (Dart)
- **Backend:** Python (Flask)

### Formatting
- Dart: `dart format`
- Python: `black`

### Linting
- Flutter: `flutter analyze`
- Python: `flake8`

### Commenting & documentation
- Public functions and services must include **doc comments**
- Complex logic should include **inline explanations**
- When behavior changes, the **README and Wiki should be updated**

### Static analysis
- Use built-in language analyzers
- Warnings should be resolved before merging into permanent branches

---

# Testing Plan & How to Run Tests

## What we test

### Unit tests
- Backend API logic
- Data transformation utilities

### Integration tests
- Flutter ↔ API communication
- Backend database interactions

### Manual checks / smoke tests
- Login & authentication
- Chat with AI interface
- Add / edit / delete allergy entries
- Viewing saved entries

---

## Test data

### Seed data strategy
Local development environments may use **demo users and sample entries** to simplify testing.

### Fixtures strategy
- Mock AI responses for deterministic tests
- Mock database entries for backend tests

### Sensitive data policy
- No real personal or health data is used in testing
- API keys are stored only in `.env` files and **never committed**

---

## How to run tests

```bash
# Flutter unit & widget tests
flutter test

# Backend unit tests
pytest

# Run all tests
flutter test && pytest