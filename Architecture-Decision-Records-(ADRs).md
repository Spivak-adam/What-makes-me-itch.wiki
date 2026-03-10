_Owners: Adam Spivak, Maddy Lazar | Last Updated 1-12-2026 | Status: Draft_

# Architecture Decision Records (ADRs)

## Purpose
Short, dated decisions with context; keep them tiny and frequent.

## ADR index
- ADR-0001: Use Flutter for the frontend UI
- ADR-0002: Use Flask for the backend API
- ADR-0003: Use MySQL for data storage

## ADR template
- **ADR ID:** ADR-XXXX
- **Date:** YYYY-MM-DD
- **Owner:** @name
- **Context:** TBD
- **Decision:** TBD
- **Consequences:** TBD

---

## ADR-0001: Use Flutter for the frontend UI

- **ADR ID:** ADR-0001  
- **Date:** 2026-01-08  
- **Owner:** @AdamSpivak  

**Context:**  
The project required a user interface where users could log symptoms and view past entries. The team needed a framework that could quickly produce a responsive UI and run easily in a browser for demonstration.

**Decision:**  
Use Flutter with Dart to build the frontend user interface.

**Consequences:**  
Developers must install the Flutter SDK and understand basic Dart syntax. However, Flutter allows rapid UI development and easy testing in a web browser.

---

## ADR-0002: Use Flask for the backend API

- **ADR ID:** ADR-0002  
- **Date:** 2026-01-08  
- **Owner:** @AdamSpivak  

**Context:**  
The application requires a backend service to handle user authentication, store journal entries, and communicate with the database.

**Decision:**  
Use a Python Flask REST API to handle backend logic and database communication.

**Consequences:**  
The backend must run separately from the frontend, requiring developers to start both services locally. However, Flask provides a lightweight and easy-to-implement API framework.

---

## ADR-0003: Use MySQL for data storage

- **ADR ID:** ADR-0003  
- **Date:** 2026-01-07  
- **Owner:** @MaddyLazar  

**Context:**  
The system needs a reliable database to store user accounts and journal entries.

**Decision:**  
Use MySQL as the primary relational database.

**Consequences:**  
Developers must install and configure MySQL locally. In return, MySQL provides reliable structured storage and integrates easily with the Flask backend.

