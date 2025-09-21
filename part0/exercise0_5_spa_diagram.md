# Exercise 0.5 - Single Page App Diagram

```mermaid
sequenceDiagram
    participant user as User
    participant browser as Browser
    participant server as Server

    user->>browser: Open https://studies.cs.helsinki.fi/exampleapp/spa
    activate browser
    browser->>server: GET /spa
    activate server
    server-->>browser: HTML document
    deactivate server

    browser->>server: GET /main.css
    activate server
    server-->>browser: CSS file
    deactivate server

    browser->>server: GET /spa.js
    activate server
    server-->>browser: JavaScript file
    deactivate server

    Note right of browser: The browser starts executing the JavaScript code\nresponsible for rendering the SPA UI

    browser->>server: GET /data.json
    activate server
    server-->>browser: [{ "content": "SPA is cool", "date": "2025-09-21" }, ...]
    deactivate server

    Note right of browser: JavaScript renders the notes dynamically on the page
    deactivate browser
```
