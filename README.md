# SyncWrite — Real-Time Collaborative Document Editor

![Flutter](https://img.shields.io/badge/Flutter-Web-02569B?logo=flutter)
![Node.js](https://img.shields.io/badge/Node.js-20-339933?logo=node.js)
![Socket.IO](https://img.shields.io/badge/Socket.IO-4-010101?logo=socket.io)
![MongoDB](https://img.shields.io/badge/MongoDB-6-47A248?logo=mongodb)
![Docker](https://img.shields.io/badge/Docker-ready-2496ED?logo=docker)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

SyncWrite lets several people edit the same rich-text document at the same time, in the browser. Changes, cursors and presence are synchronised over WebSockets, documents are versioned, and finished work can be exported to PDF, TXT or Word.

It began as our **final-year engineering project (Project III)** for the Bachelor of Engineering in Information Technology at Cosmos College of Management and Technology (affiliated to Pokhara University), Nepal, and was graded **A**. This repository contains the project, later extended with containerisation and infrastructure-as-code.

- **Live demo:** currently offline. The hosted backend is no longer running, so the app is best tried locally with Docker Compose (see [Running locally](#running-locally)).
- **Project report and defence slides:** [`FinalDefenseFinalYearProj.pdf`](FinalDefenseFinalYearProj.pdf), [`FinalDefenseSlide FYP.pdf`](FinalDefenseSlide%20FYP.pdf)

---

## Features

| Area | What it does |
|---|---|
| **Real-time editing** | Every keystroke is sent as a Quill *delta* over Socket.IO, applied to the server's authoritative copy and broadcast to everyone else in the document's room. |
| **Presence and cursors** | Shows who is in the document and where their cursor is. Each user gets a stable colour derived from a hash of their user ID. |
| **Sharing and permissions** | Owners share documents by e-mail as **editor** or **viewer**. Permissions are checked on every REST call and every socket event; viewers cannot submit changes. |
| **Version history** | Saved states are snapshotted automatically. The last **10 versions** are kept per document and any of them can be restored. |
| **Rich embeds** | Bar, line and pie charts, tables, images and links can be inserted and are synchronised like the rest of the document. |
| **Export** | PDF and TXT are generated in the browser; Microsoft Word (`.docx`) is generated on the server with `html-to-docx`. |
| **Writing tools** | Live word counter and a dictionary lookup with definitions and synonyms. |
| **Sign-in** | Google Sign-In on the client; the API issues a JWT used for both REST and WebSocket authentication. |

---

## Architecture

```mermaid
graph LR
    subgraph Client["Flutter Web client"]
        UI[Flutter Quill editor] --> Repo[Repositories<br/>Riverpod]
        Repo -->|REST + JWT| API
        Repo <-->|Socket.IO + JWT| WS
    end

    subgraph Server["Node.js server"]
        API[Express REST API<br/>auth, documents, history, export]
        WS[Socket.IO gateway] --> Rooms[DocumentRoomManager<br/>in-memory authoritative delta]
        WS --> Presence[PresenceManager<br/>users, cursors, colours]
        Rooms --> Queue[PersistenceQueue<br/>batched writes every 5 s]
    end

    API --> DB[(MongoDB)]
    Queue --> DB
```

### How an edit flows through the system

1. **Join.** The client opens a socket with its JWT. `socketAuth` verifies the token; the server checks that the user owns the document or has it shared with them, loads the document into an in-memory room (`DocumentRoomManager`) and sends back the current content and the user's permission.
2. **Edit.** Each local change is emitted as a `submit-op` delta. The server composes it into the room's authoritative delta and immediately relays it to the other clients with `receive-op`.
3. **Persist.** Instead of writing to MongoDB on every keystroke, the new state is staged in `PersistenceQueue`, which flushes all changed documents every **5 seconds**. Each flush increments the document version, stores a snapshot in `DocumentHistory` and prunes snapshots beyond the newest 10. Failed writes are re-queued, and the queue is flushed on `SIGTERM`, `SIGINT` and nodemon restarts so that edits are not lost when the server stops.
4. **Leave.** When the last client disconnects, the room is evicted from memory and the presence list is updated for everyone else.

Batching the writes keeps database load proportional to the number of *active documents* rather than the number of keystrokes.

---

## Tech stack

| Layer | Technologies |
|---|---|
| Frontend | Flutter Web, Flutter Quill, Riverpod, `socket_io_client`, Google Sign-In |
| Backend | Node.js 20, Express, Socket.IO 4, `quill-delta`, Mongoose, JSON Web Tokens, `html-to-docx` |
| Data | MongoDB (MongoDB Atlas in the hosted version) |
| Containers | Multi-stage Dockerfiles (backend runs as a non-root user under `dumb-init`, with a health check; frontend served by Nginx), Docker Compose |
| Infrastructure as code | Terraform (AWS VPC, public subnet, security group, EC2, Elastic IP) and Ansible (roles: `common`, `docker`, `app`, `ssl`) |
| Hosting (previous) | Netlify (frontend), Hugging Face Spaces (backend); currently offline |

---

## Project structure

```
lib/                      Flutter app
├── clients/              Socket.IO client setup
├── models/               User, document and error models
├── repository/           Auth, document, socket and local-storage repositories
├── screens/              Login, home (document list) and editor screens
└── services/             Rich embeds, export (PDF/TXT/DOCX) and dictionary
server/                   Node.js backend
├── index.js              Express + Socket.IO entry point and socket events
├── middlewares/          JWT auth for REST and sockets
├── models/               User, Document, DocumentHistory (Mongoose)
├── routes/               Auth and document REST routes
├── services/             DocumentRoomManager, PresenceManager
└── workers/              PersistenceQueue (batched MongoDB writes)
terraform/                AWS infrastructure (VPC, EC2, security group, EIP)
ansible/                  Server provisioning and app deployment roles
docker-compose.yml        Local stack: MongoDB, Redis, backend, frontend
DEPLOYMENT_GUIDE.md       Step-by-step free-tier deployment guide
```

---

## Running locally

### With Docker Compose

```bash
git clone https://github.com/Rabin-Mishra/Flutter_docs_project.git
cd Flutter_docs_project
cp .env.example .env        # set a strong JWT_SECRET_KEY and your GOOGLE_CLIENT_ID
docker compose up --build
```

The frontend is served on `http://localhost` and the API on `http://localhost:3005`.

### Without Docker

**Backend**

```bash
cd server
cp .env.example .env        # MONGO_URI, JWT_SECRET_KEY, PORT
npm install
npm run dev                 # nodemon on port 3005
```

**Frontend**

Point `host` in `lib/constants.dart` to your backend (for example `http://localhost:3005`), then:

```bash
flutter pub get
flutter run -d chrome
```

### Environment variables (backend)

| Variable | Purpose |
|---|---|
| `MONGO_URI` | MongoDB connection string |
| `JWT_SECRET_KEY` | Secret used to sign and verify JWTs. Always set a long random value. |
| `GOOGLE_CLIENT_ID` | OAuth client ID used by Google Sign-In |
| `PORT` | HTTP port (default `3005`) |

---

## REST API

All routes except `/status` and `/api/signup` require an `x-auth-token` header.

| Method | Route | Description |
|---|---|---|
| `POST` | `/api/signup` | Sign in or register and receive a JWT |
| `GET` | `/` | Current user |
| `GET` | `/status` | Health check |
| `POST` | `/doc/create` | Create a document |
| `GET` | `/docs/me` | Documents owned by or shared with the user |
| `POST` | `/doc/title` | Rename a document |
| `GET` | `/doc/:id` | Get a document (owner or shared users) |
| `POST` | `/doc/share` | Share with a user by e-mail as editor or viewer (owner only) |
| `GET` | `/doc/:id/history` | List saved versions |
| `POST` | `/doc/:id/restore/:version` | Restore a version (owner or editor) |
| `GET` | `/doc/:id/export/docx` | Download the document as `.docx` |

### Socket events

| Direction | Event | Payload |
|---|---|---|
| client → server | `join-document` | `{ documentId }` |
| client → server | `submit-op` | `{ documentId, delta }` |
| client → server | `cursor-move` | `{ documentId, index, length }` |
| server → client | `load-document` | `{ content, permission }` |
| server → client | `receive-op` | `{ delta }` |
| server → client | `presence-update` | `{ users }` |
| server → client | `cursor-update` | `{ userId, color, cursor }` |

---

## Deployment

- **Free hosting:** the demo was previously hosted this way and is currently offline. [`DEPLOYMENT_GUIDE.md`](DEPLOYMENT_GUIDE.md) walks through MongoDB Atlas, a Hugging Face Space or Koyeb for the backend, and Netlify for the frontend.
- **Own server on AWS:** `terraform/` creates a VPC, public subnet, security group, EC2 instance and Elastic IP; `ansible/site.yml` then installs Docker, deploys the stack with Docker Compose and sets up TLS with Let's Encrypt. This is a reference setup and is not currently deployed.

---

## Design notes and limitations

These are the honest edges of the current design, and the areas I would work on next:

- **Sign-in must be hardened before any public deployment.** The `/api/signup` route currently trusts the e-mail address sent by the client instead of verifying the Google ID token on the server, and the JWT secret falls back to a default value when the environment variable is missing. Before deploying again, the server must verify the Google credential (for example with `google-auth-library`), refuse to start without a strong `JWT_SECRET_KEY`, and restrict CORS to the frontend's domain. The public demo will stay offline until this is done.
- **Concurrent edits are ordered, not transformed.** The server applies deltas in the order they arrive and relays them as they are. This works well for normal collaborative typing, but two users editing the *same position at the same instant* can see their copies drift apart until the document is reloaded. Doing this properly needs operational transformation (OT) or a CRDT, which is the main next step.
- **Single server instance.** Rooms and presence live in one Node.js process's memory, so the backend cannot yet be scaled horizontally. Docker Compose and the deployment configs already provision Redis for a future Socket.IO Redis adapter (shared rooms and pub/sub across instances), but the server does not use it yet.
- **Up to 5 seconds of edits are held in memory** before they are written to MongoDB. They are flushed on a normal shutdown, but a crash could lose them.
- **No automated test suite** beyond the default Flutter widget test; testing during the project was manual and in-browser.

---

## Team

SyncWrite was built as a group final-year project by:

- Aayush Karki
- Anish Bista
- **Rabin Mishra** — _describe your role here, for example: backend real-time sync (Socket.IO rooms, presence, persistence queue), deployment and DevOps_
- Pragya Pokharel
- Pankaj Kumar Yadav

**Supervisor:** Er. Ajaya Adhikari, Department of ICT, Cosmos College of Management and Technology.

---

## License

Released under the [MIT License](LICENSE).
