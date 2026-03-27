# NutriTrack — Railway Deployment

## Folder Structure
```
nutritrack_railway/
├── app.py               ← FastAPI backend
├── requirements.txt     ← dependencies
├── Dockerfile           ← Docker build
├── railway.toml         ← Railway config (fixes Railpack error)
├── nixpacks.toml        ← Nixpacks build config
├── Procfile             ← fallback start command
├── static/              ← static files
└── templates/
    └── index.html       ← web UI
```

## Deploy to Railway

### Step 1 — Push to GitHub
```bash
git init
git add .
git commit -m "NutriTrack - Railway deployment"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/nutritrack.git
git push -u origin main
```

### Step 2 — Deploy on Railway
1. Go to https://railway.app
2. New Project → Deploy from GitHub
3. Select the `nutritrack` repo (NOT the mlops-project)
4. Railway will auto-detect `railway.toml` and use Dockerfile
5. Go to Settings → Networking → Generate Domain
6. Your app is live!

## Why this fixes the Railpack error
The `railway.toml` file tells Railway to use **Dockerfile** instead of 
Railpack auto-detection. This prevents the "Error creating build plan 
with Railpack" error.

## Local test before deploying
```bash
docker build -t nutritrack .
docker run -p 8000:8000 nutritrack
# Open http://localhost:8000
```
"# nutritrack_railway" 
"# nutritrack_railway_Main" 
"# nutritrack_railway_Main" 
"# nutritrack_railway_Main" 
