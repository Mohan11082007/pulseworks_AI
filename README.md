# PulseWorks AI

The project is organized as one parent folder containing two independent applications:

```text
pulseworks-ai/
├── frontend/       # React + Vite client
├── backend/        # Node.js + Express API
├── package.json    # Optional root-level helper commands
├── docker-compose.yml
├── PulseWorks-AI.postman_collection.json
└── README.md
```

Frontend and backend are separate packages, connected through the REST API. The frontend reads `VITE_API_URL`; the backend enables CORS for `CLIENT_ORIGIN`.

## Requirements
- Node.js 18+
- MongoDB local service or MongoDB Atlas URI

## 1. Backend setup
Open a terminal in the parent folder:

```powershell
cd backend
copy .env.example .env
npm install
npm run dev
```

Edit `backend/.env`:
```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/pulseworks_ai
JWT_SECRET=replace_with_a_random_secret_at_least_32_characters
CLIENT_ORIGIN=http://localhost:5173
```
The API runs at `http://localhost:5000`. Keep `.env` private; it is intentionally not included in this ZIP.

## 2. Frontend setup
Open a second terminal from the parent folder:

```powershell
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`.

The frontend environment file `frontend/.env.example` contains:
```env
VITE_API_URL=http://localhost:5000/api/v1
```
Copy it to `frontend/.env` if you need to override the default API URL.

## Optional root commands
From the parent folder, run `npm install` only if you want root helper scripts; each app has its own package.json and dependencies.

```bash
npm run backend
npm run frontend
npm run build
npm run seed
npm test
```

## Admin account
Register normally, then promote the account directly in MongoDB:
```js
db.users.updateOne({ email: "you@example.com" }, { $set: { role: "admin" } })
```
Public signup never accepts a role supplied by the user.

## Included functionality
- Signup/login/logout/current-user endpoints; bcrypt password hashing and JWT authentication
- Member/admin roles and API-side admin authorization
- Protected React routes and role-aware navigation
- Task creation, listing, filtering, detail, editing, and deletion
- Activity feed, analytics, and settings screens
- PNG/JPG attachments with a 5 MB limit and removal
- Local simulated AI summary and document Q&A (not connected to an external AI provider)
- Postman collection for API testing

## API routes
Base path: `/api/v1`
- `POST /auth/signup`, `POST /auth/login`, `POST /auth/logout`, `GET /auth/me`
- `GET /tasks`, `POST /tasks`, `GET /tasks/:id`, `PATCH /tasks/:id`, `DELETE /tasks/:id`
- `POST /tasks/:id/attachments`, `DELETE /tasks/:id/attachments/:attachmentId`
- `POST /tasks/:id/summarise`, `POST /tasks/:id/ask`
- `GET /admin/users` (admin only)

Uploaded assets are stored in `backend/uploads`. For production, use HTTPS, secure cookie/session strategy, rate limiting, malware scanning, and object storage.
