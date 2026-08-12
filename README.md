# MERN Login / Signup Example

This project contains a minimal MERN authentication app using MongoDB Atlas and React.

## Features
- Express backend with MongoDB Atlas via Mongoose
- User signup and login
- Password hashing with bcryptjs
- JWT auth token generation
- React frontend with login and signup pages

## Setup
1. Copy `server/.env.example` to `server/.env` and fill in `MONGO_URI`, `JWT_SECRET`, and `CLIENT_URL`.
2. Copy `client/.env.example` to `client/.env` and set `VITE_API_BASE_URL`.
3. Install dependencies:
   - `npm install`
   - `cd client && npm install`
   - `cd server && npm install`
4. Start the app:
   - `npm run server` for backend
   - `npm run client` for frontend

## Notes
- MongoDB Atlas must allow your IP or use `0.0.0.0/0` while developing.
- The frontend runs on `http://localhost:5173` by default.
- The backend runs on `http://localhost:5000` by default.
