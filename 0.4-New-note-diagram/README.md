sequenceDiagram
    participant browser
    participant server

    browser->>server: POST https://studies.cs.helsinki.fi/exampleapp/new_note
    
    Note: User inputs text and hits the
    save button which initiates the forms
    action sending data to the server.

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/notes

    Note: Server responds with a 302 status redirecting user back to the current /notes page.

    activate server
    server->>browser: HTML document
    deactivate server

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/main.css
    activate server
    server-->>browser: the css file
    deactivate server

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/main.js
    activate server
    server-->>browser: the JavaScript file
    deactivate server

    Note right of browser: The browser starts executing the JavaScript code that fetches the JSON from the server

    browser->>server: GET https://studies.cs.helsinki.fi/exampleapp/data.json
    activate server
    server-->>browser: [{ "content": "test", "date": "2026-03-18" }, ... ]
    deactivate server

    Note right of browser: The browser executes the callback function that renders the notes