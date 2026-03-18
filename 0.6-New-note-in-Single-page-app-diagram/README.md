sequenceDiagram
    participant browser
    participant server

    browser->>server: POST https://studies.cs.helsinki.fi/exampleapp/new_note_spa
    
    Note: User inputs text and hits the
    save button, javascript is used to handle the note submission and rerendering the page with the new note without reloading the page.

    server-->>browser: [{ "content": "aluta continua", "date": "2026-03-18" }, ... ]
    deactivate server
    