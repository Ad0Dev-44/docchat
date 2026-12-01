# DocChat

**An AI you can ask about any document.**

Upload a PDF or text file, then chat with an AI that answers using only that document. DocChat is a full-stack web app built for **GIN446 — Web Programming** (School of Engineering, USEK).

## Features

- Register / log in with email and password (passwords hashed with bcrypt, sessions via signed cookies)
- Upload a PDF or plain-text document; its text is extracted and stored
- Ask questions about the document — answers are grounded in its content by Gemini
- Chat history is saved per document and restored after a reload
- Optional sign-up lock (`APP_ENV`) for the public educational demo

## Tech Stack

| Layer | Technology |
|---|---|
| Front end | React 19, Vite |
| Back end | Node.js, Express 5, express-session, multer, pdf-parse |
| Database | PostgreSQL on [Neon](https://neon.tech), accessed through Prisma 6 |
| DB connection | Neon adapter over HTTPS (port 443), so it works on networks that block port 5432 |
| AI | Google Gemini (`@google/genai`) |
| Hosting | Render (production) |

## How It Works

A web app is three cooperating pieces:

1. **Front end** (`client/`): the React UI running in the browser. It draws the screen and reacts to clicks. It never touches the database and holds no secrets.
2. **Back end** (`server/`): the Express server. It owns the routes, business logic, secret keys, and the single connection to the database.
3. **Database**: PostgreSQL on Neon. Data persists across server restarts.

> **Golden rule:** the browser never talks to the database directly. It asks the server, and the server talks to the database.

**In development** two servers run: Vite on `5173` (front end) and Express on `3000` (back end). A proxy in `vite.config.js` forwards any `/api` request from 5173 to 3000.

**In production** one server runs: Express serves the built React files from `client/dist/` and answers the API from a single address, so no proxy is needed.

### Following one request (asking a question)

1. You type in `Chat.jsx` and click **Ask**, which runs `fetch('POST /api/chat', ...)`.
2. In development, the Vite proxy forwards it to Express on port 3000.
3. Middleware (`express.json`, `express-session`, `requireLogin`) runs, then the `/api/chat` route.
4. The route uses Prisma to read your document and recent messages from Neon, calls Gemini, and saves the two new `Message` rows.
5. The JSON reply goes back through the proxy and `Chat.jsx` adds the bot's bubble.

## Project Structure

```
DocChat/
├── .gitignore               # ignores node_modules/, .env, client/dist/
├── client/                  # FRONT END (React, runs in the browser)
│   ├── index.html           # the single HTML page React mounts into
│   ├── vite.config.js       # Vite settings, including the /api dev proxy
│   ├── package.json
│   ├── eslint.config.js
│   ├── public/              # static files served as-is (favicon, icons)
│   └── src/
│       ├── main.jsx         # entry point, mounts React into index.html
│       ├── App.jsx          # top component, decides which screen to show
│       ├── index.css        # the DocChat theme
│       └── components/
│           ├── LoginForm.jsx
│           ├── RegisterForm.jsx
│           ├── Uploader.jsx
│           └── Chat.jsx
└── server/                  # BACK END (Express + Prisma, runs on Node)
    ├── .env                 # SECRETS (never committed)
    ├── index.js             # the entire server: setup + all routes
    ├── package.json
    └── prisma/
        ├── schema.prisma    # database blueprint (User / Document / Message)
        └── migrations/      # auto-generated SQL history
```

Leftover files that are safe to delete: `server/generated/`, `client/src/components/ProjectCard.jsx`, `client/src/App.css`, `client/src/assets/`.

## File-by-File Guide

### Front end (`client/`)

| File | Purpose |
|---|---|
| `index.html` | The only HTML page. Contains an empty `<div id="root">` that React fills (a single-page application). |
| `src/main.jsx` | Entry point. Renders `<App />` into the root div. Rarely edited. |
| `src/App.jsx` | Top-level component. Holds `user`, `documentId`, `documentTitle`, and `registrationOpen`. Calls `/api/me` on load, then `/api/documents` to restore your latest document. Shows Uploader + Chat when logged in, otherwise the Register + Login forms. |
| `components/LoginForm.jsx` | Controlled sign-in form. Posts to `/api/login` and calls `onLoggedIn(data)` on success. Server errors appear in a red alert line. |
| `components/RegisterForm.jsx` | Sign-up form (email, name, password) posting to `/api/register`. Accepts a `disabled` prop that greys out the form on the live demo (the real block is the server's 403). |
| `components/Uploader.jsx` | Hidden `<input type="file">` inside a styled label. Builds a `FormData`, posts to `/api/upload`, then calls `onUploaded(id)`. |
| `components/Chat.jsx` | Conversation UI. Loads saved history from `/api/history` when the document changes, and sends questions to `/api/chat`. |
| `src/index.css` | The theme: colors, gradient background, cards, chat bubbles, buttons, input bar. Edit this to change the look. |
| `vite.config.js` | Contains the dev proxy `server: { proxy: { "/api": "http://localhost:3000" } }`. |
| `package.json` | React 19, Vite, ESLint. Scripts: `dev`, `build`, `preview`, `lint`. |

### Back end (`server/`)

**`index.js`** is organized in four zones:

1. **Imports**: express, express-session, bcrypt, `@google/genai`, multer, pdf-parse, Prisma and the Neon adapter.
2. **Setup**: creates the app, builds the Prisma client through the Neon adapter (throws a clear error if `DATABASE_URL` is missing), sets `IS_PRODUCTION` / `REGISTRATION_OPEN` from `APP_ENV`, and wires up `express.json()`, Gemini, multer, sessions, and the `requireLogin` middleware.
3. **Routes** (always above `app.listen`):
4. **Start**: `app.listen(3000, ...)`.

#### API Routes

| Method | Route | Description |
|---|---|---|
| GET | `/api/health` | "Is the server alive?" check |
| POST | `/api/register` | Returns 403 if sign-up is closed; otherwise hashes the password with bcrypt and creates a `User` |
| POST | `/api/login` | Looks up the user, compares the password to the stored hash, starts a session |
| GET | `/api/me` | "Who am I?" plus the `registrationOpen` flag |
| POST | `/api/logout` | Destroys the session |
| POST | `/api/upload` | *(login required)* Receives the file via multer, extracts text (PDF via pdf-parse, otherwise plain text), saves a `Document` |
| POST | `/api/chat` | *(login required)* Checks document ownership, loads the last 6 turns for memory, grounds Gemini in the document text, saves both turns, returns the reply |
| GET | `/api/history` | Returns the user's saved turns for one document |
| GET | `/api/documents` | Lists the user's documents (used to restore the active one on reload) |

Finally, `express.static(...)` and a catch-all `app.use(...)` serve the built React site in production.

#### Database (`prisma/schema.prisma`)

Uses the classic `prisma-client-js` generator and PostgreSQL (URL from `DATABASE_URL`). Three models:

- **User**: id, unique email, hashed password, name, timestamps, relations to documents and messages
- **Document**: id, title (file name), content (extracted text), owner (`userId`), messages
- **Message**: id, role (`"user"` / `"bot"`), text, owner, optional link to a document

`prisma/migrations/` holds the generated SQL history. Never hand-edit it; Prisma writes it when you run a migration.

## Getting Started

### Prerequisites

- Node.js (recent LTS or newer)
- A [Neon](https://neon.tech) PostgreSQL database
- A Google Gemini API key

### 1. Install dependencies

```bash
cd server && npm install
cd ../client && npm install
```

### 2. Configure environment variables

Create `server/.env` (this file is git-ignored; never commit it):

```env
DATABASE_URL=your_neon_connection_string
GEMINI_API_KEY=your_gemini_api_key
GEMINI_MODEL=your_gemini_model_name
SESSION_SECRET=a_long_random_string
```

`SESSION_SECRET` is optional locally (the code falls back to a dev-only default) but **must be set in production**.

### 3. Set up the database

```bash
cd server
npx prisma migrate dev
```

Migrations connect directly on port 5432. If your network blocks it, run this step from another network (or a phone hotspot). The running app itself uses HTTPS and is unaffected.

### 4. Run in development

In two terminals:

```bash
# Terminal 1: back end (http://localhost:3000)
cd server
node --watch --env-file=.env index.js

# Terminal 2: front end (http://localhost:5173)
cd client
npm run dev
```

Open <http://localhost:5173>. The Vite proxy forwards `/api` calls to Express.

### 5. Build for production

```bash
cd client
npm run build
```

This creates `client/dist/`, which Express serves alongside the API from a single address.

## Deployment (Render)

There is no `.env` file on Render. Enter the same variables (`DATABASE_URL`, `GEMINI_API_KEY`, `GEMINI_MODEL`, `SESSION_SECRET`, `APP_ENV`) in Render's dashboard; they become real environment variables read through `process.env.NAME`. Set `APP_ENV` to production to lock sign-up for the educational demo.

## Which File Do I Edit?

| I want to... | Edit |
|---|---|
| Change how the app looks | `client/src/index.css` |
| Change the logged-in / logged-out screens | `client/src/App.jsx` |
| Change the login / register forms | `LoginForm.jsx` / `RegisterForm.jsx` |
| Change upload or chat behavior in the UI | `Uploader.jsx` / `Chat.jsx` |
| Add or change a server route | `server/index.js` |
| Change the data model | `server/prisma/schema.prisma` (then run a migration) |
| Change a secret (keys, DB URL) | `server/.env` (and Render's env vars) |
| Change the dev proxy or Vite settings | `client/vite.config.js` |

## Security Notes

- Secrets live only in `server/.env`, which is git-ignored. Never paste your connection string or API keys into chats, issues, or commits.
- Passwords are hashed with bcrypt and never stored in plain text.
- Every document and chat route checks that the logged-in user owns the data.
- The `"postinstall": "prisma skills sync"` line in `server/package.json` is a leftover from a Prisma release candidate and can be safely removed; auto-running install scripts is a supply-chain risk.

## Optional Housekeeping

Safe to delete; none of these affect the running app:

- `server/generated/`
- The `postinstall` line in `server/package.json`
- `client/src/components/ProjectCard.jsx`, `client/src/App.css`, `client/src/assets/`
- The duplicate or commented `GEMINI_MODEL` line in `server/.env`

## Glossary

- **Component**: a reusable piece of UI (a function returning JSX), e.g. `Chat`
- **State**: a component's memory (`useState`); changing it re-draws the UI
- **Props**: inputs passed into a component by its parent
- **Route**: a server function tied to a URL + method
- **Middleware**: code that runs before routes on every request
- **ORM**: a translator between your code and SQL; here, Prisma
- **Migration**: generated SQL that updates the database to match the schema
- **Session / cookie**: how the server remembers you're logged in across requests
- **Proxy**: the dev-only forwarder from the front-end port to the back-end port
- **Build**: compiling React into plain files (`client/dist/`) for production

## AI Contribution Statement

The concept, design, structure, and pedagogy of this course are entirely the instructor's own. Generative AI tools (Claude, ChatGPT, and Gemini) were used as assistants to help draft, edit, and format some of the materials and to produce illustrations. Every output was reviewed, edited, and verified by the author, who remains fully responsible for the content.
