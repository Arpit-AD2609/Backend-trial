# Backend Trial - Node.js Static File Server

A simple backend project built using Node.js and the native `http` module. This project demonstrates how to serve static files, read local JSON data asynchronously, and organize server logic into reusable utility functions without using Express.

---

## Features

- 🚀 Built with Node.js (no Express)
- 📄 Serves static HTML, CSS, JavaScript, and image files
- 📂 Reads JSON data asynchronously from the local filesystem
- 🔄 Modular project structure using reusable utility functions
- ❌ Custom 404 page handling
- ⚠️ Basic 500 server error handling
- 📦 Uses modern ES Modules (`import` / `export`)

---

## Folder Structure

```
Backend-trial/
│
├── data/
│   └── data.json
│
├── public/
│   ├── index.html
│   ├── 404.html
│   ├── styles.css
│   └── ...
│
├── utils/
│   ├── getContentType.js
│   ├── getData.js
│   ├── sendResponse.js
│   └── serveStatic.js
│
├── server.js
├── package.json
└── README.md
```

---

## Technologies Used

- Node.js
- JavaScript (ES Modules)
- HTTP Module
- File System (`fs/promises`)
- Path Module

---

## Installation

Clone the repository:

```bash
git clone https://github.com/Arpit-AD2609/Backend-trial.git
```

Navigate into the project directory:

```bash
cd Backend-trial
```

Install dependencies (if required):

```bash
npm install
```

---

## Running the Project

Start the server:

```bash
node server.js
```

The server will start on:

```
http://localhost:8000
```

---

## Project Functionality

### `server.js`

- Creates the HTTP server.
- Handles incoming requests.
- Delegates static file serving to `serveStatic()`.

---

### `serveStatic.js`

- Resolves the requested file path.
- Determines the correct MIME type.
- Reads and serves files from the `public` folder.
- Returns:
  - **200** for successful requests
  - **404** if the file doesn't exist
  - **500** for unexpected server errors

---

### `sendResponse.js`

A reusable helper function that:

- Sets the HTTP status code
- Sets the `Content-Type` header
- Sends the response to the client

---

### `getContentType.js`

Returns the appropriate MIME type based on the requested file extension.

Supported file types include:

- HTML
- CSS
- JavaScript
- JSON
- PNG
- JPG
- JPEG
- GIF
- SVG

---

### `getData.js`

Reads data from:

```
data/data.json
```

It:

- Reads the JSON file
- Parses it into a JavaScript object
- Returns the parsed data
- Returns an empty array if an error occurs

---

## Learning Objectives

This project helped me learn:

- Creating an HTTP server using Node.js
- Working with ES Modules
- Serving static files
- Reading files asynchronously
- Parsing JSON data
- Handling HTTP status codes
- Writing reusable utility functions
- Organizing backend code into modules

---

## Future Improvements

- Add REST API endpoints
- Serve JSON responses
- Implement routing
- Add caching for static files
- Improve server error handling
- Prevent directory traversal attacks
- Add logging
- Support more MIME types

---

## Author

**Arpit Devashetti**

GitHub: https://github.com/Arpit-AD2609

---

## License

This project is created for learning and educational purposes.
