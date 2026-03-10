_Owners: Adam Spivak, Maddy Lazar | Last Updated 1-12-2026 | Status: Draft_

# How it Works

## Purpose
Details on the ideas behind the code; keep it digestible and link to deeper resources.

## Overview
The "What Makes Me Itch?" application is designed to help users track symptoms and possible triggers through a simple journaling interface. The system consists of three main parts:

- A **Flutter frontend** that provides the user interface.
- A **Flask backend API** that processes requests and handles application logic.
- A **MySQL database** that stores user accounts and journal entries.

Users interact with the Flutter interface through a web browser. When a user logs in or creates an entry, the frontend sends an HTTP request to the Flask API. The backend processes the request, interacts with the database if needed, and sends a response back to the frontend. The frontend then updates the interface with the returned data.

## Key algorithms / flows

### User authentication flow
1. The user enters a username and password in the Flutter login page.
2. The frontend sends a login request to the Flask backend.
3. The backend verifies the credentials against stored user records.
4. If the credentials match, the user is authenticated and allowed to access the application.

### Journal entry creation flow
1. The user writes a new journal entry in the Flutter interface.
2. The frontend sends the entry data to the backend through an API request.
3. The backend validates the request and inserts the entry into the MySQL database.
4. The backend returns a success response to the frontend.
5. The frontend updates the interface so the user can see the saved entry.

### Viewing stored entries
1. The user opens the entry history page.
2. The frontend requests the user's entries from the backend.
3. The backend retrieves the entries from the database.
4. The backend returns the results to the frontend.
5. The frontend displays the entries in the UI.

## Why this design
- Link to [System Design (with diagrams)](<System Design (with diagrams)>)
- Link to [Decision Log (short design notes)](<Decision Log (short design notes)>) / [Architecture Decision Records (ADRs)](<Architecture Decision Records (ADRs)>)