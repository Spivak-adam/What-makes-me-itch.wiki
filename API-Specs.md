_Owners: Adam Spivak, Maddy Lazar | Last Updated 1-12-2026 | Status: Draft_

# API Spec

## Purpose
Define endpoints/contracts and provide example requests/responses.

## Base URL(s)
- Dev: `http://localhost:5000`
- Staging: TBD
- Prod: TBD

## Authentication
Authentication is handled through the login endpoint.  
User passwords are hashed before being stored in the database.  
After login, the backend verifies credentials before allowing access to protected functionality.

## Endpoints

### `POST /signup`
- **Purpose:** Create a new user account

**Request**
```json
{
  "username": "testuser",
  "password": "password123"
}

Response

{
  "message": "User created successfully"
}
POST /login

Purpose: Authenticate a user and verify credentials

Request

{
  "username": "testuser",
  "password": "password123"
}

Response

{
  "message": "Login successful"
}
POST /entries

Purpose: Create a new journal entry

Request

{
  "user_id": 1,
  "entry_text": "My skin felt very itchy today after eating dairy.",
  "date": "2026-02-10"
}

Response

{
  "message": "Entry saved successfully"
}
GET /entries

Purpose: Retrieve all journal entries for a user

Example Request

GET /entries?user_id=1

Response

[
  {
    "entry_id": 1,
    "user_id": 1,
    "entry_text": "My skin felt itchy after eating dairy.",
    "date": "2026-02-10"
  }
]

This gives you a **realistic API spec** with:

- Base URL
- Auth explanation
- 4 endpoints
- Example JSON requests/responses

That is **exactly the level professors expect for a student project API spec**.

---

If you'd like, I can also help you do the **very last wiki page most templates include: Risk Register & Mitigations**, which will connect to **three of the pages you already wrote (Requirements, Decision Log, and Handoff).**