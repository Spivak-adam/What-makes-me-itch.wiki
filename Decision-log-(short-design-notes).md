_Owners: Adam Spivak, Maddy Lazar | Last Updated 1-12-2026 | Status: Draft_

# Decision Log (short design notes)

> Small entries with: the question, options, the choice, and why (date + owner). Prevents re-hashing old debates and shows your reasoning to graders.

## Decision entries
Use short entries so decisions are easy to audit and do not require re-hashing.

### Template
- **Date:** YYYY-MM-DD
- **Owner:** @name
- **Question:** TBD
- **Options considered:** A) TBD, B) TBD, C) TBD
- **Decision:** TBD
- **Why:** TBD
- **Consequences:** TBD

### Entries

- **Date:** 2026-01-09
  - **Owner:** @MaddyLazar
  - **Question:** How will we structure project documentation?
  - **Options considered:** A) GitHub Wiki only, B) Repository `/docs` folder only, C) Hybrid approach
  - **Decision:** GitHub Wiki
  - **Why:** The wiki makes it easier to organize project documentation and update pages without modifying the main codebase.
  - **Consequences:** Documentation can be updated quickly, but it is stored separately from the source code.

---

- **Date:** 2026-01-08
  - **Owner:** @AdamSpivak
  - **Question:** What frontend framework should we use for the user interface?
  - **Options considered:** A) Flutter, B) React, C) Native mobile development
  - **Decision:** Flutter
  - **Why:** Flutter allows us to quickly build a responsive UI and run it in a browser for testing and demonstration.
  - **Consequences:** Team members must install the Flutter SDK and learn basic Dart syntax.

---

- **Date:** 2026-01-08
  - **Owner:** @AdamSpivak
  - **Question:** What backend framework should handle API requests?
  - **Options considered:** A) Flask, B) Node.js/Express, C) Django
  - **Decision:** Flask
  - **Why:** Flask is lightweight and simple to integrate with a REST API and MySQL database.
  - **Consequences:** The backend requires Python dependencies and separate runtime configuration.

---

- **Date:** 2026-01-07
  - **Owner:** @MaddyLazar
  - **Question:** What database should store user accounts and journal entries?
  - **Options considered:** A) MySQL, B) PostgreSQL, C) SQLite
  - **Decision:** MySQL
  - **Why:** MySQL is widely supported, easy to configure locally, and works well with Flask.
  - **Consequences:** Developers must install and configure a local MySQL instance.

---

- **Date:** 2026-01-10
  - **Owner:** @AdamSpivak
  - **Question:** What branching strategy should be used for development?
  - **Options considered:** A) Single main branch, B) Feature branches off main, C) Multi-environment branching (dev/test/staging/main)
  - **Decision:** Multi-environment branching strategy
  - **Why:** This allows features to be tested and validated before reaching the production branch.
  - **Consequences:** Developers must follow the pull request workflow and cannot push directly to permanent branches.