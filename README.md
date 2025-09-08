# 🚀 n8n on Render

This repo deploys [n8n](https://n8n.io) to [Render](https://render.com) using Docker, with persistent storage.

## 🔧 Deployment Steps

1. Fork this repo to your GitHub.
2. Log in to [Render](https://render.com).
3. Click **New > Web Service**.
4. Connect your forked repo.
5. Select **Docker environment**.
6. Add a disk:
   - Name: `n8n_data`
   - Mount Path: `/home/node/.n8n`
   - Size: `1GB`
7. Add environment variables:
   ```
   N8N_BASIC_AUTH_ACTIVE=true
   N8N_BASIC_AUTH_USER=admin
   N8N_BASIC_AUTH_PASSWORD=supersecurepassword
   WEBHOOK_TUNNEL_URL=https://your-app.onrender.com
   ```
8. Deploy 🎉

## 🔑 Default Login
- **Username:** admin  
- **Password:** supersecurepassword (change this!)  

## ✅ Persistence
Workflows are saved on the attached Render disk. They will survive restarts/redeploys.
