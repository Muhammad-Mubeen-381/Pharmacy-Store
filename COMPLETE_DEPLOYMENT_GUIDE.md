# 🌐 Complete Deployment Guide - Pharmacy Store Website

This comprehensive guide will walk you through deploying your Pharmacy Store website online so it's accessible worldwide. We'll cover everything from creating a GitHub repository to deploying your database and hosting your application.

---

## 📋 Table of Contents

1. [Prerequisites](#prerequisites)
2. [Step 1: Create GitHub Repository](#step-1-create-github-repository)
3. [Step 2: Prepare Your Code](#step-2-prepare-your-code)
4. [Step 3: Choose Your Hosting Platform](#step-3-choose-your-hosting-platform)
5. [Step 4: Deploy Database](#step-4-deploy-database)
6. [Step 5: Deploy Backend](#step-5-deploy-backend)
7. [Step 6: Deploy Frontend](#step-6-deploy-frontend)
8. [Step 7: Connect Everything](#step-7-connect-everything)
9. [Step 8: Post-Deployment Setup](#step-8-post-deployment-setup)
10. [Troubleshooting](#troubleshooting)

---

## Prerequisites

Before starting, ensure you have:
- ✅ A GitHub account ([Sign up here](https://github.com/signup))
- ✅ Git installed on your computer ([Download Git](https://git-scm.com/downloads))
- ✅ Your pharmacy store code ready
- ✅ An email account for database and backend hosting signup

---

## Step 1: Create GitHub Repository

### 1.1 Create Repository on GitHub

1. **Go to GitHub**: Visit [github.com](https://github.com) and sign in
2. **Create New Repository**:
   - Click the **"+"** icon in the top right
   - Select **"New repository"**
   - Repository name: `pharmacy-store` (or your preferred name)
   - Description: "Pharmacy Store Management System - Full Stack Application"
   - Choose **Public** (free) or **Private**
   - **DO NOT** initialize with README, .gitignore, or license (we'll add these)
   - Click **"Create repository"**

### 1.2 Initialize Git in Your Project

Open your terminal/command prompt in your project folder and run:

```bash
# Navigate to your project directory
cd C:\Users\User\Desktop\Pharmacy_Store

# Initialize Git repository
git init

# Add all files to staging
git add .

# Create your first commit
git commit -m "Initial commit: Pharmacy Store Management System"

# Add GitHub remote (replace YOUR_USERNAME with your GitHub username)
git remote add origin https://github.com/YOUR_USERNAME/pharmacy-store.git

# Rename branch to main (if needed)
git branch -M main

# Push to GitHub
git push -u origin main
```

**Note**: You'll be asked for your GitHub username and password (use a Personal Access Token, not your password).

---

## Step 2: Prepare Your Code

### 2.1 Create/Update .gitignore

Ensure your `.gitignore` file exists and includes:

```gitignore
# Dependencies
node_modules/
npm-debug.log*
yarn-debug.log*
yarn-error.log*

# Environment variables
.env
.env.local
.env.production

# OS files
.DS_Store
Thumbs.db

# IDE files
.vscode/
.idea/
*.swp
*.swo

# Logs
logs/
*.log

# Database
*.sql.backup
*.sql.bak

# Build files (if any)
dist/
build/
```

### 2.2 Create Environment Variables Template

Create `backend/.env.example` file:

```env
# Database Configuration
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_password_here
DB_NAME=pharmacy_store
DB_PORT=3306

# Server Configuration
PORT=3000
NODE_ENV=production

# JWT Secret (generate a random string)
JWT_SECRET=your-super-secret-jwt-key-change-this-in-production

# Email Configuration (for notifications)
EMAIL_USER=your-email@gmail.com
EMAIL_PASS=your-app-password
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587

# Frontend URL (will be updated after deployment)
FRONTEND_URL=https://your-frontend-url.com
```

**Important**: Never commit your actual `.env` file to GitHub!

---

## Step 3: Choose Your Hosting Platform

### Recommended Option: **Render.com** ⭐

**Why Render?**
- ✅ Free tier available for all services
- ✅ Easy setup and deployment
- ✅ Free MySQL database
- ✅ Free static site hosting
- ✅ Automatic SSL certificates
- ✅ Auto-deploy from GitHub

**Alternative Options:**
1. **Railway.app** - Great free tier ($5 credit/month)
2. **Vercel** (Frontend) + **PlanetScale** (Database) - Excellent performance
3. **Heroku** - Requires credit card but has free tier

**We'll use Render.com for this guide**, but the process is similar for other platforms.

---

## Step 4: Deploy Database

### 4.1 Create MySQL Database on Render

1. **Sign up for Render**: Go to [render.com](https://render.com) and sign up (use GitHub login for easier setup)

2. **Create MySQL Database**:
   - Click **"New +"** button
   - Select **"PostgreSQL"** (Render offers PostgreSQL, which is compatible with MySQL syntax for most cases)
   - **OR** if MySQL is available, select **"MySQL"**
   - Name: `pharmacy-store-db`
   - Database: `pharmacy_store`
   - Region: Choose closest to you (e.g., `Oregon (US West)`)
   - Plan: **Free**
   - Click **"Create Database"**

3. **Get Database Connection Details**:
   - Once created, click on your database
   - You'll see connection details:
     - **Internal Database URL**: `postgresql://user:password@hostname:5432/database`
     - **External Database URL**: For connections from outside Render
     - Copy these details (you'll need them)

### 4.2 Alternative: Use PlanetScale (MySQL-Compatible)

If you prefer MySQL specifically:

1. **Sign up**: Go to [planetscale.com](https://planetscale.com)
2. **Create Database**:
   - Click **"Create database"**
   - Name: `pharmacy-store`
   - Region: Choose closest
   - Plan: **Free (Hobby)**
3. **Get Connection String**:
   - Go to **"Connect"** → **"Connect with"**
   - Copy the connection string

### 4.3 Run Database Schema

After creating your database, you need to create the tables:

**Option A: Using Render Database Dashboard**
1. Click on your database in Render
2. Find the **"Connect"** or **"Console"** option
3. Open the SQL console
4. Copy the contents of `backend/database/schema.sql`
5. Paste and execute

**Option B: Using MySQL Client (Recommended)**
1. Download MySQL Workbench or use command line
2. Connect using the External Database URL from Render
3. Run `backend/database/schema.sql`

**Option C: Using a Database Management Tool**
- Use tools like DBeaver, TablePlus, or phpMyAdmin
- Connect using your database credentials
- Execute the schema file

### 4.4 Seed Default Users (Optional)

After creating tables, you can seed default users:
- You'll need to run the seed script manually or create users via signup
- The seed script (`backend/database/seed-users.js`) requires Node.js and database connection

---

## Step 5: Deploy Backend

### 5.1 Create Web Service on Render

1. **Go to Render Dashboard**: Click **"New +"** → **"Web Service"**

2. **Connect GitHub Repository**:
   - Click **"Connect account"** if not already connected
   - Select your `pharmacy-store` repository
   - Click **"Connect"**

3. **Configure Backend Service**:
   - **Name**: `pharmacy-store-backend`
   - **Region**: Same as your database
   - **Branch**: `main`
   - **Root Directory**: `backend`
   - **Runtime**: `Node`
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`
   - **Plan**: **Free**

4. **Add Environment Variables**:
   Click **"Advanced"** → **"Add Environment Variable"** and add:

   ```env
   DB_HOST=<your-database-host>
   DB_USER=<your-database-user>
   DB_PASSWORD=<your-database-password>
   DB_NAME=pharmacy_store
   DB_PORT=3306 (or 5432 for PostgreSQL)
   PORT=10000
   NODE_ENV=production
   JWT_SECRET=<generate-a-random-string-here>
   EMAIL_USER=<your-email@gmail.com>
   EMAIL_PASS=<your-gmail-app-password>
   EMAIL_HOST=smtp.gmail.com
   EMAIL_PORT=587
   FRONTEND_URL=https://pharmacy-store-frontend.onrender.com
   ```

   **Where to find database credentials:**
   - In Render database dashboard, look for "Connections" or "Internal Database URL"
   - Parse the URL: `postgresql://user:password@hostname:port/database`

5. **Generate JWT Secret**:
   Run this in your terminal to generate a secure secret:
   ```bash
   node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
   ```

6. **Create Web Service**: Click **"Create Web Service"**

7. **Wait for Deployment**: Render will build and deploy your backend (takes 3-5 minutes)

8. **Note Your Backend URL**: 
   - Once deployed, your backend URL will be: `https://pharmacy-store-backend.onrender.com`
   - Save this URL for the next step

### 5.2 Verify Backend is Running

1. Open your backend URL in browser: `https://pharmacy-store-backend.onrender.com/health`
2. You should see: `{"status":"OK","message":"Pharmacy Store API is running"}`
3. If you see an error, check the logs in Render dashboard

---

## Step 6: Deploy Frontend

### 6.1 Update Frontend API URL

Before deploying, update the frontend to use your production backend URL:

1. **Open**: `frontend/js/api-service.js`
2. **Find**: The `getApiBaseUrl()` function
3. **Update**: Change the production URL:

```javascript
const productionApiUrl = 'https://pharmacy-store-backend.onrender.com/api';
```

4. **Commit and Push**:
```bash
git add frontend/js/api-service.js
git commit -m "Update API URL for production"
git push origin main
```

### 6.2 Deploy Frontend to Render (Static Site)

1. **Create Static Site**:
   - In Render dashboard, click **"New +"** → **"Static Site"**
   - Connect your GitHub repository (if not already)

2. **Configure Static Site**:
   - **Name**: `pharmacy-store-frontend`
   - **Branch**: `main`
   - **Root Directory**: `frontend/pages`
   - **Build Command**: Leave empty (or `echo "No build needed"`)
   - **Publish Directory**: `frontend/pages`
   - **Plan**: **Free**

3. **Create Static Site**: Click **"Create Static Site"**

4. **Wait for Deployment**: Render will deploy your frontend

5. **Note Your Frontend URL**: 
   - Your site will be at: `https://pharmacy-store-frontend.onrender.com`
   - This URL is accessible worldwide!

### 6.3 Alternative: Deploy Frontend to Vercel (Recommended for Frontend)

Vercel offers better performance for static sites:

1. **Sign up**: Go to [vercel.com](https://vercel.com) and sign in with GitHub

2. **Import Project**:
   - Click **"Add New"** → **"Project"**
   - Import your `pharmacy-store` repository
   - **Framework Preset**: Other
   - **Root Directory**: `frontend/pages`
   - Click **"Deploy"**

3. **Your Site URL**: Vercel will give you a URL like `pharmacy-store.vercel.app`

4. **Update API URL**: If using Vercel, update `api-service.js` before deploying

---

## Step 7: Connect Everything

### 7.1 Update Backend CORS Settings

Your backend needs to allow requests from your frontend:

1. **Edit**: `backend/server.js`
2. **Update CORS allowed origins**:

```javascript
const allowedOrigins = [
    'http://localhost:8000',
    'http://localhost:3000',
    'https://pharmacy-store-frontend.onrender.com', // Your Render frontend URL
    'https://pharmacy-store.vercel.app', // If using Vercel
    process.env.FRONTEND_URL || 'https://pharmacy-store-frontend.onrender.com'
];
```

3. **Commit and Push**:
```bash
git add backend/server.js
git commit -m "Update CORS for production frontend"
git push origin main
```

4. **Redeploy**: Render will auto-deploy when you push

### 7.2 Update Backend Environment Variables

Update the `FRONTEND_URL` environment variable in Render:
1. Go to your backend service in Render
2. Click **"Environment"** tab
3. Update `FRONTEND_URL` to your actual frontend URL
4. Save changes (this will trigger a redeploy)

---

## Step 8: Post-Deployment Setup

### 8.1 Create Default Users

You need to create admin and user accounts. You can do this by:

**Option A: Use Signup (Recommended)**
1. Go to your frontend URL
2. Click "Admin" → "Sign Up" to create an admin account
3. Click "Sign Up" to create a user account

**Option B: Run Seed Script Locally**
1. Update your local `.env` with production database credentials
2. Run: `cd backend && npm run seed`
3. Default credentials:
   - Admin: `admin@pharmastore.pk` / `admin123`
   - User: `user@pharmastore.pk` / `user123`

### 8.2 Test Your Deployment

Test these features:
- ✅ Frontend loads correctly
- ✅ User signup/login works
- ✅ Admin login works
- ✅ Medicines display correctly
- ✅ Cart functionality works
- ✅ Orders can be created
- ✅ Database connection is working

### 8.3 Set Up Custom Domain (Optional)

If you have a custom domain:

1. **In Render**:
   - Go to your service
   - Click **"Settings"** → **"Custom Domains"**
   - Add your domain
   - Update DNS records as instructed

2. **Update Environment Variables**:
   - Update `FRONTEND_URL` with your custom domain
   - Update CORS settings

---

## Troubleshooting

### Backend Won't Start

**Problem**: Backend deployment fails or crashes

**Solutions**:
- Check logs in Render dashboard
- Verify all environment variables are set
- Ensure database connection details are correct
- Check that `package.json` has correct start script
- Verify Node.js version compatibility

### Database Connection Errors

**Problem**: "Database connection failed"

**Solutions**:
- Verify database credentials in environment variables
- Check if database is running in Render
- Ensure database host allows connections from your backend
- For Render: Use "Internal Database URL" if backend and DB are on same network
- Verify database name exists

### CORS Errors

**Problem**: Frontend can't make API requests

**Solutions**:
- Update CORS settings in `backend/server.js`
- Add your frontend URL to allowed origins
- Verify `FRONTEND_URL` environment variable is set
- Check browser console for specific CORS error

### Frontend Can't Connect to Backend

**Problem**: API calls fail with network errors

**Solutions**:
- Verify backend URL in `frontend/js/api-service.js`
- Check backend is running (visit `/health` endpoint)
- Verify backend URL is correct (include `https://`)
- Check browser console for error messages

### Environment Variables Not Working

**Problem**: Variables not being read

**Solutions**:
- Ensure variables are set in Render dashboard
- Variable names must match exactly (case-sensitive)
- Restart service after adding variables
- Check `.env` file is not committed (use `.env.example`)

### Database Schema Errors

**Problem**: Tables don't exist or SQL errors

**Solutions**:
- Run schema file completely from start
- Check for syntax errors in `schema.sql`
- Verify you're connected to correct database
- Check MySQL vs PostgreSQL compatibility

---

## Quick Reference: All URLs

After deployment, you'll have:

- **Frontend URL**: `https://pharmacy-store-frontend.onrender.com`
- **Backend URL**: `https://pharmacy-store-backend.onrender.com`
- **API Endpoint**: `https://pharmacy-store-backend.onrender.com/api`
- **Health Check**: `https://pharmacy-store-backend.onrender.com/health`
- **Database**: Accessible via Render dashboard

---

## Next Steps

1. ✅ **Monitor Your Application**:
   - Check Render logs regularly
   - Monitor database usage
   - Set up error alerts if available

2. ✅ **Backup Your Database**:
   - Export database regularly
   - Use Render's backup feature if available

3. ✅ **Improve Security**:
   - Change default passwords
   - Use strong JWT secrets
   - Enable HTTPS (automatic on Render)
   - Review environment variables

4. ✅ **Optimize Performance**:
   - Enable caching if needed
   - Optimize database queries
   - Monitor response times

5. ✅ **Scale When Needed**:
   - Upgrade to paid plans for more resources
   - Add CDN for static assets
   - Optimize images and assets

---

## Summary

You've successfully deployed:
- ✅ GitHub repository created
- ✅ Database deployed and configured
- ✅ Backend API deployed and running
- ✅ Frontend deployed and accessible
- ✅ Everything connected and working

**Your website is now live and accessible worldwide! 🌍**

---

## Need Help?

- **Render Documentation**: https://render.com/docs
- **GitHub Documentation**: https://docs.github.com
- **MySQL Documentation**: https://dev.mysql.com/doc/
- **Node.js Documentation**: https://nodejs.org/docs

---

**Congratulations on deploying your Pharmacy Store! 🎉💊**

