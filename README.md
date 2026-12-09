# Simple Flask App (DevOps Assignment)

A simple Python Flask web application packaged with Docker and managed using Git and GitHub.

## Endpoints
- `GET /` — Returns a welcome message (`Hello! Welcome to the DevOps Flask Application.`)
- `GET /health` — Returns health status (`{"status": "healthy"}`)

## Prerequisites
- Python 3.x
- Git
- GitHub account
- Docker Desktop

## Git Commands Used
```powershell
git init -b main
git config user.name "Khushbu"
git config user.email "kuhumodak88@gmail.com"
git status
git add .
git commit -m "Initial commit: add Flask app, requirements.txt, and .gitignore"
git remote add origin https://github.com/Khushbu155/simple-flask-app.git
git push -u origin main

# Feature branch & PR workflow
git checkout -b feature/health-endpoint
git add app.py
git commit -m "Add /health endpoint to Flask app"
git push -u origin feature/health-endpoint
# Created and merged Pull Request #1 on GitHub, then synced main:
git checkout main
git pull origin main
```

## Docker Commands
```powershell
# Build the image
docker build -t simple-flask-app:v1 .

# Verify image
docker images simple-flask-app

# Run the container
docker run -d -p 5000:5000 --name flask-container simple-flask-app:v1

# View containers and logs
docker ps
docker logs flask-container

# Stop, restart, and remove container
docker stop flask-container
docker restart flask-container
docker stop flask-container
docker rm flask-container
```

## How to Test the Application
With the container running on port `5000`:
- Open `http://localhost:5000/` in a browser or run:
  ```powershell
  curl http://localhost:5000/
  curl http://localhost:5000/health
  ```
