# Express Fundamentals

Four small, standalone Express.js practice projects covering routing basics, EJS templating, middleware and error handling, and a RESTful posts app.

## Overview

This repository collects the projects I built while learning Express.js. Each folder is an independent project with its own `package.json` and dependencies — there is no single app at the repository root. The projects progress from basic request handling to a complete (in-memory) CRUD application rendered with EJS.

## Features / Topics Covered

| Project | Topics covered | Entry point |
| --- | --- | --- |
| `ExpressDir/` | Express basics: starting a server, sending responses (text, JSON, HTML), routing, path parameters, and query strings. The route examples are kept as commented notes in the file; only the server listener is active. | `index.js` |
| `EJSDIR/` | Server-side templating with EJS: setting the view engine and views directory with `path`, passing data to templates, EJS includes (`views/includes/`), conditionals and loops in templates. Active routes: `/` (home), `/rolldice` (random dice value), `/ig/:username` (profile page with a followers list). | `index.js` |
| `MIDDLEWARES/` | Writing middleware (including a logger example and a token-check middleware), a custom `ExpressError` class, route-level middleware, centralized error handling, and a 404 handler. Routes include `/`, `/random`, `/api`, `/err`, and `/admin`. | `app.js` |
| `REST_CLASS/` | RESTful CRUD for posts: list, create, view, edit (PATCH), and delete posts using EJS forms, `method-override` for PATCH/DELETE from HTML forms, `uuid` for post IDs, URL-encoded body parsing, and static files from `public/`. Main route: `/posts`. | `index.js` |

## Tech Stack

| Technology | Used for |
| --- | --- |
| Node.js | JavaScript runtime |
| Express 5 | Web framework (routing, middleware, request/response handling) |
| EJS | Server-side HTML templating (`EJSDIR/`, `REST_CLASS/`) |
| method-override | Supporting PATCH and DELETE from HTML forms (`REST_CLASS/`) |
| uuid | Generating unique post IDs (`REST_CLASS/`) |

## Project Structure

```text
Express-Fundamentals/
├── ExpressDir/
│   ├── index.js            # Express basics (route examples as commented notes)
│   └── package.json
├── EJSDIR/
│   ├── index.js            # EJS setup and routes
│   ├── views/
│   │   ├── home.ejs
│   │   ├── rolldice.ejs
│   │   ├── instagram.ejs
│   │   ├── error.ejs
│   │   └── includes/       # Shared head/footer partials
│   └── package.json
├── MIDDLEWARES/
│   ├── app.js              # Middleware and error-handling examples
│   ├── ExpressError.js     # Custom error class
│   └── package.json
├── REST_CLASS/
│   ├── index.js            # RESTful posts routes (in-memory data)
│   ├── public/
│   │   └── style.css
│   ├── views/              # index, new, show, and edit post pages
│   └── package.json
├── .gitignore
└── README.md
```

## Prerequisites

- [Node.js](https://nodejs.org/) and npm installed
- A web browser to open the local pages

## Getting Started / How to Run

Each project runs separately, and all four use **port 8080**, so start one at a time. From the repository root, pick a project folder, install its dependencies, and start it:

```bash
# Example: REST_CLASS
cd REST_CLASS
npm install
npm start
```

Then open the project in your browser:

| Project | Start command (inside its folder) | Open in browser |
| --- | --- | --- |
| `ExpressDir/` | `npm install && npm start` | http://localhost:8080 (server only — see Notes) |
| `EJSDIR/` | `npm install && npm start` | http://localhost:8080, http://localhost:8080/rolldice, http://localhost:8080/ig/yourname |
| `MIDDLEWARES/` | `npm install && npm start` | http://localhost:8080, http://localhost:8080/random, http://localhost:8080/api?token=giveaccess |
| `REST_CLASS/` | `npm install && npm start` | http://localhost:8080/posts |

`npm start` runs the entry file listed in the table above (`node index.js`, or `node app.js` for `MIDDLEWARES/`). Press `Ctrl + C` in the terminal to stop a server before starting another project.

## Notes & Limitations

- These are learning projects, not production applications. There are no automated tests, no authentication, and no deployment setup.
- In `ExpressDir/`, the routing/response examples are commented out as study notes; only the server listener runs, so pages return Express's default 404 until an example is uncommented.
- In `EJSDIR/`, the Instagram page uses a hard-coded followers list. A version that loads profile data from a `data.json` file (and renders `error.ejs` for unknown users) is present but commented out, and `data.json` is not included.
- In `MIDDLEWARES/`, the token check is a teaching example with a hard-coded token (`giveaccess`), not real access control. The `/err` and `/admin` routes intentionally throw errors to demonstrate the error handler.
- In `REST_CLASS/`, posts are stored in an in-memory array seeded with three sample posts, so all changes are lost when the server restarts. There is no database, no input validation, and no root (`/`) route — start at `/posts`. Opening, editing, or updating a post ID that does not exist is not handled gracefully.
- All projects hard-code port 8080, so only one can run at a time.

## Future Improvements

- Uncomment and organize the `ExpressDir/` examples into separate, runnable route demos.
- Add a `data.json`-backed profile lookup (or a small database) to `EJSDIR/`.
- Persist `REST_CLASS/` posts in a database (for example MongoDB) and add validation plus proper 404 handling for unknown post IDs.
- Read the port from an environment variable (for example `process.env.PORT`) instead of hard-coding 8080.
- Add basic automated tests for the routes.

## Author

**Muhammad Hilal**

- GitHub: https://github.com/MuhammadHilal072
- LinkedIn: https://www.linkedin.com/in/muhammad-hilal-376197359/
