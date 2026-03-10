_Owners: Adam Spivak, Maddy Lazar | Last Updated 1-12-2026 | Status: Draft_

# Requirements & Scope

> Your key project requirements in condensed form. Include any important user stories, features or detailed specifications, metrics (e.g., responsiveness, reliability, projected number of users), project risks, plus links to important resources (Requirements Doc). Keeps the project feasible and ties testing back to intent.

## Condensed requirements
### Functional requirements
1. Users can create an account and log in to the application.
2. Users can create journal entries to record symptoms, possible triggers, or daily notes.
3. Users can view and organize previous entries to help identify patterns over time.

### Non-functional requirements (metrics)
- Responsiveness: Pages and user actions should load within approximately 1–2 seconds under normal conditions.
- Reliability: User entries must be stored correctly in the database with minimal risk of data loss.
- Scale / projected users: Designed for small-scale usage (dozens to a few hundred users).
- Security baseline: Passwords are hashed before storage and authentication is required to access user data.

## Key user stories
- As a **user**, I want **to record my symptoms and possible triggers**, so that **I can track patterns related to itching or irritation**.
- As a **user**, I want **to log in and securely access my account**, so that **my personal health information stays private**.

## Scope
### In-scope (this term)
- User account creation and login
- Basic authentication system
- Creating and saving symptom journal entries
- Viewing previously saved entries
- Backend API and database storage
- Flutter frontend interface

### Out-of-scope
- Medical diagnosis or treatment recommendations
- Integration with wearable devices or external health APIs
- Advanced analytics or machine learning predictions
- Large-scale production deployment

## Project risks (high-level)
- Risk: Limited development time during the academic term → Mitigation: see [Risk Register & Mitigations](<Risk Register & Mitigations>)
- Risk: Backend and frontend integration issues → Mitigation: see [Risk Register & Mitigations](<Risk Register & Mitigations>)
- Risk: Data storage or entry handling errors → Mitigation: see [Risk Register & Mitigations](<Risk Register & Mitigations>)