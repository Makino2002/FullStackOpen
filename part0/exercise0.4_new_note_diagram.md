# Exercise 0.4 - New Note Diagram

```mermaid
sequenceDiagram
    participant User
    participant Browser
    participant Server

    Note left of Browser: The notes page has already been loaded and JavaScript is running\n(initial notes fetched with GET /data.json)

    User->>Browser: Type new content into the text field
    Note right of Browser: JavaScript updates the form (DOM) and enables the Save button

    User->>Browser: Click "Save" button
    activate Browser
    Note right of Browser: JavaScript collects data from the form,\nvalidates it (e.g. not empty)
    Browser->>Server: POST https://studies.cs.helsinki.fi/exampleapp/api/notes
    activate Server
    Note left of Server: Server receives the request, validates and saves the note (e.g. to JSON file or DB)
    Server-->>Browser: 201 Created, { "id": 42, "content": "...", "date": "2025-09-21" }
    deactivate Server

    Note right of Browser: JavaScript receives the response (callback/promise)
    Browser->>Browser: Update UI: append new note to the list\n(or re-render the list)
    deactivate Browser

    Note over User,Browser: User sees the new note on the page
```
