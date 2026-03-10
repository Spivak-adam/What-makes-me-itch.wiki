_Owners: Adam Spivak, Maddy Lazar | Last Updated 1-12-2026 | Status: Draft_

# Release Plan & Notes (milestones/demos)

> For each milestone: what’s new, how to try it, and known issues. Helps you plan demos, communicate change, and track progress over the term.

## Milestones

### Milestone 1 — Basic UI Prototype (Target: 2026-01-20)

**What’s new**
- Initial Flutter user interface
- Basic journal entry interface
- Local storage for testing entries
- Navigation between main screens

**How to try it**
1. Run the Flutter application locally.
2. Create a sample journal entry and view it in the entry list.

**Known issues**
- Entries are stored locally and not yet connected to the backend.
- Login functionality is not implemented yet.

---

### Milestone 2 — Backend Integration & Authentication (Target: 2026-02-15)

**What’s new**
- Flask backend API created
- MySQL database added for storing users and entries
- Login and sign-up pages connected to backend
- Password hashing implemented for security

**How to try it**
1. Start the Flask backend server.
2. Launch the Flutter app in the browser.
3. Create a new account and log in.
4. Create and save journal entries.

**Known issues**
- Error handling is limited if the backend is unavailable.
- UI validation for some input fields is still basic.

---

### Milestone 3 — Entry Organization & Demo Preparation (Target: 2026-03-10)

**What’s new**
- Ability to view and organize saved entries
- Improved UI layout and navigation
- Bug fixes and stability improvements
- Demo-ready version of the application

**How to try it**
1. Start the backend server.
2. Run the Flutter application.
3. Log in with a test account.
4. Create and review entries to see how they are stored and displayed.

**Known issues**
- Advanced analytics and pattern detection are not implemented.
- Some UI improvements may still be needed after testing.

---

## Demo readiness checklist (per milestone)
- [ ] Tests passing
- [ ] Demo script updated: [Demo Scripts](<Demo Scripts>)
- [ ] Release notes updated: [Release Notes / Changelog](<Release Notes - Changelog>)