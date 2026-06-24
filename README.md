# Snip.ly — URL Shortener

A full-stack URL shortener application built with **Node.js + Express + TypeScript** on the backend and **React + TypeScript** on the frontend. Paste any long URL and get a clean, shareable short link with click tracking.

---

## Features

- Shorten any valid URL to a 6-character code (e.g. `snip.ly/gh3x2k`)
- Instant redirect when a short link is visited
- Click tracking per link
- Dashboard showing all created links with stats
- In-memory storage (SQLite option documented below)
- Fully typed with TypeScript on both frontend and backend

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Node.js, Express, TypeScript |
| Frontend | React, TypeScript, Vite |
| Storage | In-memory (default) / SQLite (optional) |
| Styling | CSS Modules |

---

## Project Structure

```
snip.ly/
├── backend/
│   ├── src/
│   │   ├── index.ts          # Express server entry point
│   │   ├── routes/
│   │   │   └── links.ts      # POST /api/links, GET /api/links
│   │   ├── controllers/
│   │   │   └── linkController.ts
│   │   └── store/
│   │       └── memoryStore.ts  # In-memory link storage
│   ├── package.json
│   └── tsconfig.json
│
├── frontend/
│   ├── src/
│   │   ├── App.tsx
│   │   ├── components/
│   │   │   ├── ShortenForm.tsx
│   │   │   └── LinkList.tsx
│   │   └── api/
│   │       └── links.ts      # API client functions
│   ├── package.json
│   └── tsconfig.json
│
└── README.md
```

---

## Prerequisites

Make sure you have the following installed:

- [Node.js](https://nodejs.org/) v18 or higher
- npm v9 or higher

Verify your versions:

```bash
node --version
npm --version
```

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/your-username/sniply.git
cd sniply
```

### 2. Set up the backend

```bash
cd backend
npm install
npm run dev
```

The backend server will start on **http://localhost:4000**

### 3. Set up the frontend

Open a new terminal tab:

```bash
cd frontend
npm install
npm run dev
```

The frontend will start on **http://localhost:5173**

Open your browser and visit **http://localhost:5173** to use the app.

---

## API Reference

### `POST /api/links`

Create a new short link.

**Request body:**
```json
{
  "url": "https://example.com/very/long/url"
}
```

**Response:**
```json
{
  "id": "1",
  "code": "abc123",
  "originalUrl": "https://example.com/very/long/url",
  "shortUrl": "http://localhost:4000/abc123",
  "clicks": 0,
  "createdAt": "2025-06-24T10:00:00.000Z"
}
```

---

### `GET /api/links`

Returns all created short links.

**Response:**
```json
[
  {
    "id": "1",
    "code": "abc123",
    "originalUrl": "https://example.com/very/long/url",
    "shortUrl": "http://localhost:4000/abc123",
    "clicks": 14,
    "createdAt": "2025-06-24T10:00:00.000Z"
  }
]
```

---

### `GET /:code`

Redirects to the original URL and increments the click counter.

**Example:** `GET http://localhost:4000/abc123` → `301 Redirect` to original URL

---

## Environment Variables

Create a `.env` file in the `backend/` directory:

```env
PORT=4000
BASE_URL=http://localhost:4000
```

| Variable | Default | Description |
|----------|---------|-------------|
| `PORT` | `4000` | Port the Express server listens on |
| `BASE_URL` | `http://localhost:4000` | Base URL used to construct short links |

---

## Optional: SQLite Storage

By default, links are stored in memory and will be lost on server restart. To enable persistent SQLite storage:

1. Install the SQLite dependency:

```bash
cd backend
npm install better-sqlite3
npm install --save-dev @types/better-sqlite3
```

2. In `backend/src/store/`, replace `memoryStore.ts` with `sqliteStore.ts` and update the import in `linkController.ts`.

The database file `links.db` will be created automatically in the `backend/` directory.

---

## Available Scripts

### Backend

| Script | Description |
|--------|-------------|
| `npm run dev` | Start backend in development mode with hot reload |
| `npm run build` | Compile TypeScript to JavaScript |
| `npm start` | Run the compiled production build |

### Frontend

| Script | Description |
|--------|-------------|
| `npm run dev` | Start Vite dev server with hot reload |
| `npm run build` | Build frontend for production |
| `npm run preview` | Preview the production build locally |

---

## Production Build

To build and run both services for production:

```bash
# Build backend
cd backend
npm run build
npm start

# Build frontend (in a separate terminal)
cd frontend
npm run build
npm run preview
```

---

## License

MIT — free to use and modify.

---

> Built as a full-stack TypeScript demo. Backend: Node.js + Express. Frontend: React + Vite.
