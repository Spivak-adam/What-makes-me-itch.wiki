_Owners: Adam Spivak, Maddy Lazar | Last Updated 1-12-2026 | Status: Draft_

# Developer Setup & Project Conventions

> Step-by-step: how to get the code, set it up, run it, and where things live in the repo. Reduces setup time for new contributors and TAs and avoids “works on my machine.”

## Quick start (step-by-step)
1. Clone the repository
2. Install backend and frontend prerequisites
3. Configure environment variables
4. Run the backend server
5. Run the Flutter frontend

## Prerequisites
- Runtime(s): Python 3.10+, Dart / Flutter SDK
- Package manager(s): pip (Python), pub (Flutter)
- Database(s): MySQL
- Tooling (Docker/Make/etc.): Git, Flutter CLI

## Clone and setup
```bash
git clone https://github.com/<your-repo-url>.git
cd what-makes-me-itch
Backend setup
cd backend
pip install -r requirements.txt
Flutter setup
cd ../flutter_app
flutter pub get
Environment variables

## The backend requires environment variables to connect to the database.

DB_HOST = Database host (ex: localhost)

DB_USER = MySQL username

DB_PASSWORD = MySQL password

DB_NAME = Database name

## These can be configured in a .env file or exported in the system environment before running the backend.

Run locally
Start backend
cd backend
python app.py

## The backend server will start on:

http://localhost:5000
Start Flutter app
cd flutter_app
flutter run -d chrome

The Flutter web interface will launch in the browser and communicate with the backend through HTTP requests.

Branching Strategy

This repository uses a multi-environment, gated branching strategy to ensure stability and safe promotion of code from development to production. The permanent branches are dev, test, staging, and main, which represent active development, quality assurance, pre-production, and production environments, respectively.

New features are created by branching off staging into a feature/* branch. When development is complete, the developer opens a pull request from the feature branch into dev, where features are first integrated. Once merged into dev, changes are promoted to test for validation and quality checks. If issues are found during testing, the developer is notified and must fix the problem in their original feature branch before submitting a new pull request to dev. If the changes pass validation in test, they are promoted to staging for final verification.

Only stable, fully validated code is merged from staging into main, which represents the production environment. Direct pushes to permanent branches are restricted, and all changes flow through pull requests to maintain consistency, traceability, and reliability.