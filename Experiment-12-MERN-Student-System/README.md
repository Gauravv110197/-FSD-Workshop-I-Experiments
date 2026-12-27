# Experiment-12-MERN-Student-System

## Aim
Student Management System using React, Express, MongoDB, Docker and Render.

## Steps to run
```bash
# Terminal 1
cd backend
npm install
cp .env.example .env    # put your MongoDB URI here
node server.js
# Terminal 2
cd frontend
npm install
npm run dev             # http://localhost:5173
```

## Docker
```bash
docker build -t sms-backend ./backend
docker run -d -p 5000:5000 --env-file backend/.env sms-backend
docker build -t sms-frontend --build-arg VITE_API_BASE_URL=http://localhost:5000 ./frontend
docker run -d -p 5173:80 sms-frontend
```
For local MongoDB, use host.docker.internal instead of 127.0.0.1 in the URI.

## Render
1. Backend: New > Web Service, Root Directory `Experiment-12-MERN-Student-System/backend`, runtime Docker. Set MONGODB_URI (Atlas) and CLIENT_ORIGIN.
2. Frontend: New > Static Site, Root Directory `Experiment-12-MERN-Student-System/frontend`, build `npm install && npm run build`, publish `dist`. Set VITE_API_BASE_URL to the backend URL.
3. Set CLIENT_ORIGIN to the frontend URL (no trailing slash) and redeploy the backend.
4. In Atlas, allow Render's outbound IP addresses in the network access list.

## Result
_Write in your own words after running the program._
