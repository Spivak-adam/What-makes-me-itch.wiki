_Owners: Adam Spivak, Maddy Lazar | Last Updated 1-12-2026 | Status: Draft_

# System Design (with diagrams)

> The big picture: main parts, how they talk, data flow, key assumptions, and links to important resources (Design Doc). Builds a shared mental model so teammates and reviewers can follow your design.

## Big picture
### Components
- Client/UI: Flutter web application that allows users to log in and create/view journal entries.
- API/service(s): Flask backend API that handles authentication, entry creation, and communication with the database.
- Data store(s): MySQL database used to store user accounts and journal entries.
- External dependencies: Python libraries (Flask, Werkzeug), Flutter packages, and HTTP requests used for communication between the frontend and backend.

### Data flow
1. The user interacts with the Flutter UI (login, create entry, view entries).
2. The UI sends HTTP requests to the Flask backend API.
3. The backend processes the request, interacts with the MySQL database, and returns the appropriate response to the UI.

## Diagram
Use a simple diagram that communicates the main parts and how they talk.

```mermaid
flowchart LR
  User --> FlutterUI
  FlutterUI -->|HTTP Request| FlaskAPI
  FlaskAPI -->|Query| MySQLDB
  MySQLDB -->|Data Response| FlaskAPI
  FlaskAPI -->|JSON Response| FlutterUI