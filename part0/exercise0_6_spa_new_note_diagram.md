# Exercise 0.6 - New Note in Single Page App Diagram

```mermaid
sequenceDiagram
    participant user as User
    participant browser as Browser
    participant server as Server

    Note over user,browser: The SPA page and JavaScript are already loaded

    user->>browser: Type a new note into the text field
    Note right of browser: JavaScript updates the DOM with the new input value

    user->>browser: Click "Save"
    activate browser
    Note right of browser: JavaScript creates a new note object\nwith content and date

    browser->>server: POST /new_note_spa { "content": "...", "date": "2025-09-21" }
    activate server
    Note left of server: Server saves the note (e.g. appends to data.json or database)
    server-->>browser: 201 Created (success)
    deactivate server

    Note right of browser: Without reloading the page,\nJavaScript adds the new note to the notes list
    browser->>browser: Re-render updated notes array in DOM
    deactivate browser

    Note over user,browser: The user sees the new note immediately\n(no full page reload needed)
```
