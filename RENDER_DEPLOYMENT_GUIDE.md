# 🚀 Complete Render Deployment Guide - Pharmacy Store

This is a step-by-step guide to deploy your Pharmacy Store application to Render.com.

## 📋 Prerequisites

1. **GitHub Account** - Your code needs to be on GitHub
2. **Render Account** - Sign up at [render.com](https://render.com) (free tier available)
3. **Gmail Account** - For email service (or any SMTP service)

---

## 🎯 Step-by-Step Deployment

### Step 1: Prepare Your Code for GitHub

1. **Initialize Git Repository** (if not already done):
   ```bash
   git init
   git add .
   git commit -m "Initial commit - Ready for deployment"
   ```

2. **Create GitHub Repository**:
   - Go to [GitHub](https://github.com) and create a new repository
   - Name it: `pharmacy-store` (or any name you prefer)
   - **Don't** initialize with README, .gitignore, or license

3. **Push to GitHub**:
   ```bash
   git remote add origin https://github.com/YOUR_USERNAME/pharmacy-store.git
   git branch -M main
   git push -u origin main
   ```

---

### Step 2: Create MySQL Database on Render

1. **Go to Render Dashboard**:
   - Visit [dashboard.render.com](https://dashboard.render.com)
   - Sign in or create an account

2. **Create New Database**:
   - Click **"New +"** button
   - Select **"PostgreSQL"** (Render's free tier offers PostgreSQL, not MySQL)
   - **OR** if MySQL is available, select **"MySQL"**
   - **Name**: `pharmacy-store-db`
   - **Database**: `pharmacy_store`
   - **User**: (auto-generated)
   - **Region**: Choose closest to you
   - **Plan**: Free
   - Click **"Create Database"**

3. **Wait for Database to be Ready** (takes 1-2 minutes)

4. **Get Database Connection Details**:
   - Click on your database
   - Copy the **Internal Database URL** or note down:
     - **Host**
     - **Port**
     - **Database Name**
     - **User**
     - **Password**

> ⚠️ **Important**: If Render only offers PostgreSQL, you'll need to:
> - Either use a different database provider (like PlanetScale, Railway, or Aiven) for MySQL
> - Or convert your database schema to PostgreSQL (more complex)

---

### Step 3: Deploy Backend to Render

1. **Create New Web Service**:
   - In Render dashboard, click **"New +"**
   - Select **"Web Service"**

2. **Connect GitHub Repository**:
   - Click **"Connect account"** if not connected
   - Authorize Render to access your GitHub
   - Select your `pharmacy-store` repository

3. **Configure Backend Service**:
   - **Name**: `pharmacy-store-backend`
   - **Environment**: `Node`
   - **Region**: Choose closest to you
   - **Branch**: `main`
   - **Root Directory**: `backend` (important!)
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`
   - **Plan**: Free

4. **Add Environment Variables**:
   Click **"Advanced"** → **"Add Environment Variable"** and add:

   ```
   NODE_ENV=production
   PORT=10000
   ```

   Then add database variables (use the values from Step 2):
   ```
   DB_HOST=your-database-host-from-render
   DB_USER=your-database-user
   DB_PASSWORD=your-database-password
   DB_NAME=pharmacy_store
   DB_PORT=5432  (for PostgreSQL) or 3306 (for MySQL)
   ```

   Add JWT secret:
   ```
   JWT_SECRET=your-super-secret-jwt-key-change-this-to-random-string
   ```
   > Generate a strong secret: You can use: `openssl rand -base64 32` or any random string generator

   Add email configuration:
   ```
   EMAIL_USER=your-email@gmail.com
   EMAIL_PASSWORD=your-gmail-app-password
   ```
   > For Gmail App Password: Go to Google Account → Security → 2-Step Verification → App Passwords

5. **Click "Create Web Service"**

6. **Wait for Deployment** (takes 3-5 minutes)

7. **Note Your Backend URL**:
   - Once deployed, your backend will be at: `https://pharmacy-store-backend.onrender.com`
   - Copy this URL - you'll need it for the frontend

---

### Step 4: Set Up Database Schema

1. **Connect to Your Database**:
   - Option A: Use Render's built-in database console (if available)
   - Option B: Use a MySQL client (like MySQL Workbench, DBeaver, or command line)
   - Option C: Use a web-based SQL client

2. **Run the Schema**:
   - Open `backend/database/schema.sql` from your project
   - **Important**: If using PostgreSQL, you may need to convert MySQL syntax:
     - `AUTO_INCREMENT` → `SERIAL` or `GENERATED ALWAYS AS IDENTITY`
     - `TIMESTAMP DEFAULT CURRENT_TIMESTAMP` → `TIMESTAMP DEFAULT NOW()`
     - `TEXT` → `TEXT` (same)
     - Remove `ENGINE=InnoDB` and `DEFAULT CHARSET=utf8mb4`
   
   - Copy and paste the SQL into your database console
   - Execute the script

3. **Seed Default Users** (Optional):
   - You can create users via the signup form after deployment
   - Or manually insert admin user in the database

---

### Step 5: Update Frontend API URL

1. **Update API Service**:
   - Open `frontend/js/api-service.js`
   - Find the `getApiBaseUrl()` function
   - Update line 13 with your actual backend URL:
   ```javascript
   const productionApiUrl = 'https://pharmacy-store-backend.onrender.com/api';
   ```
   - Replace `pharmacy-store-backend` with your actual backend service name

2. **Commit and Push Changes**:
   ```bash
   git add frontend/js/api-service.js
   git commit -m "Update API URL for production"
   git push origin main
   ```

---

### Step 6: Deploy Frontend to Render

1. **Create New Static Site**:
   - In Render dashboard, click **"New +"**
   - Select **"Static Site"**

2. **Connect GitHub Repository**:
   - Select the same `pharmacy-store` repository

3. **Configure Frontend**:
   - **Name**: `pharmacy-store-frontend`
   - **Branch**: `main`
   - **Root Directory**: `frontend/pages` (important!)
   - **Build Command**: Leave empty or `echo "No build needed"`
   - **Publish Directory**: `frontend/pages`
   - **Plan**: Free

4. **Click "Create Static Site"**

5. **Wait for Deployment** (takes 1-2 minutes)

6. **Note Your Frontend URL**:
   - Your frontend will be at: `https://pharmacy-store-frontend.onrender.com`
   - Copy this URL

---

### Step 7: Update CORS Settings

1. **Update Backend CORS**:
   - Open `backend/server.js`
   - Find the `allowedOrigins` array
   - Add your frontend URL:
   ```javascript
   const allowedOrigins = [
       'http://localhost:8000',
       'http://localhost:3000',
       'https://pharmacy-store-frontend.onrender.com'  // Add this
   ];
   ```

2. **Commit and Push**:
   ```bash
   git add backend/server.js
   git commit -m "Update CORS for production frontend"
   git push origin main
   ```

3. **Render will auto-deploy** the changes

---

### Step 8: Test Your Deployment

1. **Test Backend**:
   - Visit: `https://pharmacy-store-backend.onrender.com/health`
   - Should return: `{"status":"OK","message":"Pharmacy Store API is running"}`

2. **Test Frontend**:
   - Visit: `https://pharmacy-store-frontend.onrender.com`
   - Try to sign up a new user
   - Check browser console for any errors

3. **Test API Connection**:
   - Open browser DevTools (F12)
   - Go to Network tab
   - Try to sign up or login
   - Check if API calls are successful

---

## 🔧 Troubleshooting

### Backend Won't Start

**Check Logs**:
- Go to your backend service in Render
- Click "Logs" tab
- Look for error messages

**Common Issues**:
- ❌ Database connection failed
  - **Fix**: Verify all database environment variables are correct
  - Check database is running and accessible

- ❌ Port error
  - **Fix**: Ensure `PORT=10000` is set (Render uses port 10000)

- ❌ Missing dependencies
  - **Fix**: Check `package.json` has all dependencies listed

### Database Connection Errors

**Check**:
- Database is running (green status in Render)
- Environment variables match database credentials
- Database name is correct
- Port is correct (5432 for PostgreSQL, 3306 for MySQL)

### CORS Errors

**Symptoms**: Browser console shows CORS errors

**Fix**:
- Update `allowedOrigins` in `backend/server.js` with your frontend URL
- Ensure frontend URL is exact (including `https://`)
- Redeploy backend after changes

### Frontend Can't Connect to Backend

**Check**:
- Backend URL in `frontend/js/api-service.js` is correct
- Backend is running (check `/health` endpoint)
- CORS is configured correctly
- No typos in the URL

### Database Schema Issues

**If using PostgreSQL instead of MySQL**:
- Convert MySQL syntax to PostgreSQL
- Or use an external MySQL provider:
  - **PlanetScale** (free tier available)
  - **Railway** (MySQL available)
  - **Aiven** (free tier)

---

## 📝 Post-Deployment Checklist

- [ ] Backend is deployed and running
- [ ] Database is created and schema is executed
- [ ] All environment variables are set
- [ ] Frontend is deployed
- [ ] Frontend API URL is updated
- [ ] CORS is configured correctly
- [ ] Backend health check works (`/health`)
- [ ] Frontend loads without errors
- [ ] User signup works
- [ ] User login works
- [ ] API calls are successful (check Network tab)

---

## 🔐 Security Notes

1. **Change Default Passwords**: If you seeded default users, change their passwords
2. **Strong JWT Secret**: Use a long, random string for `JWT_SECRET`
3. **Environment Variables**: Never commit `.env` files to GitHub
4. **Database Credentials**: Keep them secure in Render's environment variables

---

## 💡 Tips

1. **Free Tier Limits**:
   - Render free tier: 750 hours/month (enough for always-on)
   - Services may spin down after 15 minutes of inactivity
   - First request after spin-down may be slow (cold start)

2. **Custom Domain**:
   - Render allows custom domains on free tier
   - Update CORS and API URLs if you add a custom domain

3. **Monitoring**:
   - Use Render's built-in logs and metrics
   - Set up alerts for errors

4. **Database Backups**:
   - Export your database regularly
   - Render provides automatic backups on paid plans

---

## 🆘 Need Help?

- **Render Documentation**: https://render.com/docs
- **Render Support**: support@render.com
- **Check Logs**: Always check Render logs first for errors

---

## 🎉 You're Done!

Your Pharmacy Store should now be live on Render! 

**Your URLs**:
- Frontend: `https://pharmacy-store-frontend.onrender.com`
- Backend: `https://pharmacy-store-backend.onrender.com`
- API: `https://pharmacy-store-backend.onrender.com/api`

Share your frontend URL with users to start using your pharmacy store!

---

**Good luck with your deployment! 🚀**

