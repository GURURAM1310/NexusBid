# NexusBid Deployment Guide

This guide provides step-by-step instructions for deploying the NexusBid auction platform, which consists of a React frontend and a Node.js backend with WebSocket support.

## Project Structure

- `backend/`: Node.js/Express server with Socket.io for real-time features
- `frontend/`: React/Vite application

## Prerequisites

- Node.js installed locally
- GitHub account
- Vercel account (for frontend)
- Railway account (for backend)
- Railway CLI installed (`npm install -g @railway/cli`)

## Backend Deployment (Railway)

### 1. Prepare Backend for Production

Update CORS origins in `backend/server.js` to allow your frontend domain:

```javascript
const io = new Server(server, {
  cors: {
    origin: ['http://localhost:5173', 'http://localhost:3000', 'http://127.0.0.1:5173', 'https://your-frontend-url.vercel.app'],
    methods: ['GET', 'POST', 'PUT', 'DELETE'],
    credentials: true
  }
});

app.use(cors({ origin: ['http://localhost:5173', 'http://localhost:3000', 'http://127.0.0.1:5173', 'https://your-frontend-url.vercel.app'], credentials: true }));
```

Replace `'https://your-frontend-url.vercel.app'` with your actual Vercel URL after frontend deployment.

### 2. Install and Login to Railway CLI

```bash
npm install -g @railway/cli
railway login
```

### 3. Deploy Backend

```bash
cd backend
railway init
# Choose "Empty Project" and name it (e.g., "nexusbid-backend")
railway link  # If not auto-linked
railway up
```

Note the Railway URL (e.g., `https://nexusbid-backend.up.railway.app`).

## Frontend Deployment (Vercel)

### 1. Update API and Socket URLs

In `frontend/src/services/api.js`:
```javascript
const API_URL = 'https://your-railway-url.up.railway.app/api';
```

In `frontend/src/socket/socket.js`:
```javascript
const SOCKET_URL = 'https://your-railway-url.up.railway.app';
```

Replace with your actual Railway URL.

### 2. Deploy to Vercel

#### Option A: Update Existing Project
- In Vercel dashboard, go to project settings
- Set **Root Directory** to `frontend`
- Ensure build settings: Command `npm run build`, Output `dist`
- Push changes to GitHub to trigger redeploy

#### Option B: New Project
- Create new Vercel project
- Connect to GitHub repo
- Set root directory to `frontend` (if monorepo)
- Deploy

Note the Vercel URL (e.g., `https://nexusbid.vercel.app`).

### 3. Final Backend Update

Update `backend/server.js` CORS with the Vercel URL and redeploy:

```bash
railway up
```

## Testing

1. Visit Vercel URL
2. Test authentication (login/register)
3. Test real-time features (auctions, bidding)
4. Check browser console for API/socket errors

## Important Notes

- **Database**: Currently uses local SQLite file. For production persistence, consider Railway PostgreSQL.
- **Free Tiers**: Monitor Railway/Vercel usage limits.
- **Environment Variables**: Add any required env vars in Railway/Vercel dashboards.
- **Troubleshooting**: Check deployment logs in both platforms for errors.

## Local Development

```bash
# Backend
cd backend
npm install
npm start

# Frontend (new terminal)
cd frontend
npm install
npm run dev
```

Visit `http://localhost:5173` for frontend, backend runs on `http://localhost:3001`.