_Owners: Adam Spivak, Maddy Lazar | Last Updated 1-12-2026 | Status: Draft_

# Developer Setup & Project Conventions

> Step-by-step: how to get the code, set it up, run it, and where things live in the repo. Reduces setup time for new contributors and TAs and avoids “works on my machine.”

## Quick start (step-by-step)
1. Clone the repo
2. Install prerequisites
3. Configure environment
4. Run locally
5. Run tests

## Prerequisites
- Runtime(s): TBD
- Package manager(s): TBD
- Database(s): TBD
- Tooling (Docker/Make/etc.): TBD

## Clone and setup
```bash
git clone TBD
cd TBD
TBD
```

## Environment variables
- `TBD` = TBD
- `TBD` = TBD

## Run locally
```bash
# start deps
TBD

# run app
TBD
```

## Branching Strategy

This repository uses a multi-environment, gated branching strategy to ensure stability and safe promotion of code from development to production. The permanent branches are `dev`, `test`, `staging`, and `main`, which represent active development, quality assurance, pre-production, and production environments, respectively. 

New features are created by branching off `staging` into a `feature/*` branch. When development is complete, the developer opens a pull request from the feature branch into `dev`, where features are first integrated. Once merged into `dev`, changes are promoted to `test` for validation and quality checks. If issues are found during testing, the developer is notified and must fix the problem in their original feature branch before submitting a new pull request to `dev`. If the changes pass validation in `test`, they are promoted to `staging` for final verification. 

Only stable, fully validated code is merged from `staging` into `main`, which represents the production environment. Direct pushes to permanent branches are restricted, and all changes flow through pull requests to maintain consistency, traceability, and reliability.


## Repo layout (conventions)
- `/what-makes-me-itch`: Is the master branch that holds both the backend and the Flutter app.
- `/backend`: Holds and runs the Python Flask backend that controls the AI
- `/flutter_app`: Holds and runs the Flutter app.
Both run locally with different ports to communicate with each other.

## Wiki editing workflow (optional but recommended)
- Decide whether edits happen in GitHub UI or via a local git workflow.
- If using git locally, clone the wiki repo and push changes to the default branch to publish.

