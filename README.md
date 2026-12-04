# PulseWorks AI

A full-stack starter implementation based on the supplied project specification.

## Requirements
- Node.js 20+
- MongoDB running locally or a MongoDB Atlas connection string

## 1. Start the backend
```bash
cd server
copy .env.example .env
npm install
npm run dev
```
On macOS/Linux, use `cp .env.example .env` instead of `copy`.

Edit `server/.env` and set `MONGO_URI` and a long `JWT_SECRET`.

## 2. Start the frontend
Open a second terminal:
```bash
cd client
npm install
npm run dev
```
Open the Vite URL shown in the terminal (usually http://localhost:5173).

The frontend expects the API at `http://localhost:5000/api/v1`. Set `VITE_API_URL` in `client/.env` if needed.

## First admin user
Sign up normally. To make an account an admin, update that user's `role` field to `admin` in MongoDB. Never expose an admin-role selector in public signup.

## Included
- Signup/login/logout using bcrypt password hashing and JWT
- Member/admin roles and protected admin endpoint
- Task create, list, filter, detail, update and delete
- PNG/JPG upload validation with a 5 MB limit
- Basic AI-summary and document-question UI demonstrations

## Important limitations
The "Summarise" and "Ask Your Documents" actions are demo placeholders, not connected to a real AI model or retrieval-augmented generation system. Add an AI provider and document-processing pipeline before presenting those as production AI features. Uploaded files are stored locally in `server/uploads`; use object storage for deployment. This is a learning starter, not a production-hardened deployment.
