# GitHub & Coolify Deployment Guide

This guide outlines the steps to set up your repository and deploy the Livestock Inventory app (using PostgreSQL) to a VPS via Coolify.

## 1. Create a GitHub Repository
1. Log in to [GitHub](https://github.com/).
2. Click the **+** icon in the top right and select **New repository**.
3. **Repository name**: `livestock-inventory-app` (or your preferred name).
4. **Visibility**: Public or Private (Private is recommended for apps with sensitive logic).
5. **Initialize**: Leave "Add a README file" unchecked for now.
6. Click **Create repository**.

## 2. Push Your Code to GitHub
Open your terminal in your project's root directory:
```bash
git init
git add .
git commit -m "Initial commit: Livestock App with PostgreSQL"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/livestock-inventory-app.git
git push -u origin main
```

## 3. Set Up Coolify on Your VPS
1. **Connect to your VPS** via SSH.
2. **Install Coolify** (if not already installed) using the official script:
   ```bash
   wget -q https://get.coollabs.io/coolify/install.sh -O install.sh; sudo bash install.sh
   ```
3. Once installed, access the Coolify dashboard at `http://your-vps-ip:3000`.

## 4. Deploy the App in Coolify
1. **Connect GitHub**: Go to **Sources** in Coolify and connect your GitHub account.
2. **Create New Project**: Go to **Projects** -> **Create New Project**.
3. **Add PostgreSQL Resource**:
   - Select **Databases** -> **PostgreSQL**.
   - Coolify will provision a Docker container for your database. Note the internal connection string.
4. **Add Application**:
   - Select **Applications** -> **GitHub Repository**.
   - Choose your `livestock-inventory-app` repo and the `main` branch.
5. **Configure Environment Variables**:
   - In the application's **Variables** tab, add your database connection details (e.g., `DATABASE_URL`, `DB_PASSWORD`) provided by the Coolify PostgreSQL resource.
6. **Deploy**: Click **Deploy**. Coolify will build and host your app.

## 5. Domain & SSL
- In the application settings, add your **FQDN** (e.g., `app.yourfarm.com`).
- Coolify will automatically handle SSL certificates via Traefik.
