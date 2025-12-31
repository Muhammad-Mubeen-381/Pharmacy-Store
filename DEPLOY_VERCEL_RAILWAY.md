# 🚀 Deploy to Vercel or Railway - Complete Guide

Both platforms offer **FREE tiers** perfect for your pharmacy store project!

---

## 🎯 Platform Comparison

| Feature | Vercel | Railway |
|---------|--------|---------|
| **Free Tier** | ✅ Yes | ✅ Yes ($5 credit/month) |
| **Frontend** | ⭐⭐⭐ Excellent | ✅ Good |
| **Backend** | ✅ Serverless Functions | ⭐⭐⭐ Excellent |
| **Database** | ❌ Need external (PlanetScale) | ✅ Built-in MySQL |
| **Ease of Use** | ⭐⭐⭐ Very Easy | ⭐⭐⭐ Very Easy |
| **Best For** | Frontend + Serverless | Full-stack apps |

---

## 📋 Option 1: Deploy to Railway (Recommended for Full-Stack)

Railway is **FREE** with $5 credit/month (enough for small projects) and offers:
- ✅ Backend hosting
- ✅ Frontend hosting  
- ✅ MySQL database included
- ✅ Easy deployment

### Step 1: Prepare Your Code

1. **Create `.gitignore`** in root (if not exists):
```gitignore
node_modules/
.env
.DS_Store
*.log
```

2. **Update `frontend/js/api-service.js`** - I've already updated it, but verify:
```javascript
// The file now auto-detects environment
// For Railway, update this line after deployment:
return 'https://your-backend-url.railway.app/api';
```

### Step 2: Push to GitHub

```bash
# Initialize git (if not done)
git init
git add .
git commit -m "Ready for Railway deployment"

# Push to GitHub
git remote add origin https://github.com/YOUR_USERNAME/pharmacy-store.git
git branch -M main
git push -u origin main
```

### Step 3: Deploy Backend to Railway

1. **Go to [railway.app](https://railway.app)**
   - Sign up with GitHub (free)

2. **Create New Project**
   - Click "New Project"
   - Select "Deploy from GitHub repo"
   - Authorize Railway to access your GitHub
   - Select your `pharmacy-store` repository

3. **Configure Backend Service**
   - Railway will auto-detect it's a Node.js project
   - Click on the service that was created
   - Go to **Settings** tab
   - Set **Root Directory**: `backend`
   - Set **Start Command**: `npm start`
   - Railway will auto-detect `package.json` in backend folder

4. **Add Environment Variables**
   - Go to **Variables** tab
   - Click "New Variable"
   - Add these one by one:
   ```
   PORT=3000
   JWT_SECRET=your-strong-secret-key-here-make-it-long
   DB_HOST=localhost
   DB_USER=root
   DB_PASSWORD=your-password
   DB_NAME=pharmacy_store
   DB_PORT=3306
   EMAIL_USER=your-email@gmail.com
   EMAIL_PASSWORD=your-app-password
   NODE_ENV=production
   ```
   ⚠️ **Don't set DB values yet** - we'll add MySQL database next!

5. **Add MySQL Database**
   - In your Railway project, click **"+ New"**
   - Select **"Database"** → **"Add MySQL"**
   - Railway will create a MySQL database
   - **Copy the connection details** that appear

6. **Update Database Environment Variables**
   - Go back to your backend service → **Variables**
   - Update these with the database connection details Railway provided:
   ```
   DB_HOST=containers-us-west-xxx.railway.app (from Railway)
   DB_USER=root (from Railway)
   DB_PASSWORD=xxxxx (from Railway)
   DB_NAME=railway (from Railway)
   DB_PORT=3306 (from Railway)
   ```

7. **Run Database Schema**
   - Click on your MySQL database service
   - Go to **"Data"** tab or **"Connect"** tab
   - Use Railway's MySQL console or connect via MySQL client
   - Copy contents of `backend/database/schema.sql`
   - Paste and execute in the MySQL console
   - This creates all tables

8. **Seed Default Users**
   - You can either:
     - Use the signup forms in your app, OR
     - Connect to MySQL and manually create users, OR
     - Modify seed script to work with Railway's MySQL

9. **Get Your Backend URL**
   - Railway will generate a URL like: `https://pharmacy-store-production.up.railway.app`
   - Copy this URL - you'll need it for frontend

### Step 4: Deploy Frontend to Railway

1. **Add Another Service**
   - In your Railway project, click **"+ New"**
   - Select **"GitHub Repo"** → Select your repository again

2. **Configure Frontend**
   - Go to **Settings** tab
   - Set **Root Directory**: `frontend/pages`
   - Set **Start Command**: Leave empty (or use a simple HTTP server)
   - Railway can serve static files, but you might need to add a simple server

3. **Alternative: Use Railway's Static File Serving**
   - Create a simple `server.js` in `frontend/pages`:
   ```javascript
   const express = require('express');
   const path = require('path');
   const app = express();
   
   app.use(express.static(__dirname));
   
   app.get('*', (req, res) => {
       res.sendFile(path.join(__dirname, 'index.html'));
   });
   
   const PORT = process.env.PORT || 3001;
   app.listen(PORT, () => {
       console.log(`Frontend server running on port ${PORT}`);
   });
   ```
   - Add `package.json` in `frontend/pages`:
   ```json
   {
     "name": "pharmacy-frontend",
     "version": "1.0.0",
     "scripts": {
       "start": "node server.js"
     },
     "dependencies": {
       "express": "^4.18.2"
     }
   }
   ```

4. **Update Frontend API URL**
   - Update `frontend/js/api-service.js`:
   ```javascript
   return 'https://your-backend-url.railway.app/api';
   ```
   - Commit and push:
   ```bash
   git add .
   git commit -m "Update API URL for Railway"
   git push
   ```

5. **Update CORS in Backend**
   - In `backend/server.js`, update CORS:
   ```javascript
   app.use(cors({
       origin: [
           'https://your-frontend-url.railway.app',
           'http://localhost:8000' // for local dev
       ],
       credentials: true
   }));
   ```

### Step 5: Generate Public URLs

1. **Backend:**
   - Go to backend service → **Settings** → **Generate Domain**
   - Railway will create: `https://pharmacy-store-backend.railway.app`

2. **Frontend:**
   - Go to frontend service → **Settings** → **Generate Domain**
   - Railway will create: `https://pharmacy-store-frontend.railway.app`

3. **Update URLs:**
   - Update frontend API URL with backend domain
   - Update CORS with frontend domain

### ✅ Railway Deployment Complete!

**Your URLs:**
- Backend: `https://your-backend.railway.app`
- Frontend: `https://your-frontend.railway.app`

---

## 📋 Option 2: Deploy to Vercel (Frontend) + Railway (Backend)

This combo gives you the best of both worlds!

### Part A: Deploy Backend to Railway

Follow **Step 3** from Option 1 above to deploy backend to Railway.

### Part B: Deploy Frontend to Vercel

1. **Go to [vercel.com](https://vercel.com)**
   - Sign up with GitHub (free)

2. **Import Project**
   - Click **"Add New"** → **"Project"**
   - Import from GitHub → Select your repository

3. **Configure Project**
   - **Framework Preset**: Other
   - **Root Directory**: `frontend/pages`
   - **Build Command**: Leave empty (no build needed)
   - **Output Directory**: `.` (current directory)
   - Click **"Deploy"**

4. **Update API URL**
   - After deployment, Vercel gives you a URL like: `https://pharmacy-store.vercel.app`
   - Update `frontend/js/api-service.js`:
   ```javascript
   return 'https://your-backend-url.railway.app/api';
   ```
   - Commit and push → Vercel auto-redeploys

5. **Update CORS in Backend**
   - In `backend/server.js`:
   ```javascript
   app.use(cors({
       origin: [
           'https://pharmacy-store.vercel.app',
           'https://pharmacy-store-git-main.vercel.app', // Vercel preview URLs
           'http://localhost:8000'
       ],
       credentials: true
   }));
   ```

### ✅ Vercel + Railway Deployment Complete!

**Your URLs:**
- Backend (Railway): `https://your-backend.railway.app`
- Frontend (Vercel): `https://pharmacy-store.vercel.app`

---

## 🔧 Important Configuration Files

### 1. Update `backend/server.js` CORS

```javascript
const cors = require('cors');

app.use(cors({
    origin: [
        'https://your-frontend-url.vercel.app',  // Vercel
        'https://your-frontend-url.railway.app', // Railway
        'http://localhost:8000'                   // Local dev
    ],
    credentials: true
}));
```

### 2. Update `frontend/js/api-service.js`

```javascript
const getApiBaseUrl = () => {
    if (window.location.hostname !== 'localhost' && window.location.hostname !== '127.0.0.1') {
        // Production: Update with your backend URL
        return 'https://your-backend-url.railway.app/api';
    }
    return 'http://localhost:3000/api';
};
```

### 3. Environment Variables Checklist

**For Railway Backend:**
```
✅ PORT (Railway sets this automatically)
✅ JWT_SECRET (create a strong random string)
✅ DB_HOST (from Railway MySQL)
✅ DB_USER (from Railway MySQL)
✅ DB_PASSWORD (from Railway MySQL)
✅ DB_NAME (from Railway MySQL)
✅ DB_PORT (usually 3306)
✅ EMAIL_USER (your Gmail)
✅ EMAIL_PASSWORD (Gmail app password)
✅ NODE_ENV=production
```

---

## 🗄️ Database Setup on Railway

### Step 1: Create MySQL Database
- Railway → New → Database → MySQL
- Railway creates it automatically

### Step 2: Get Connection Details
- Click on MySQL service
- Go to "Variables" tab
- Copy: `MYSQLHOST`, `MYSQLUSER`, `MYSQLPASSWORD`, `MYSQLDATABASE`, `MYSQLPORT`

### Step 3: Update Backend Environment Variables
```
DB_HOST=${MYSQLHOST}
DB_USER=${MYSQLUSER}
DB_PASSWORD=${MYSQLPASSWORD}
DB_NAME=${MYSQLDATABASE}
DB_PORT=${MYSQLPORT}
```

### Step 4: Run Schema
- Use Railway's MySQL console
- Or connect via MySQL Workbench
- Run `backend/database/schema.sql`

### Step 5: Seed Users
- Use app signup, OR
- Manually create via MySQL console

---

## 🆘 Troubleshooting

### Railway Issues

**Backend won't start?**
- Check environment variables are set
- Verify Root Directory is `backend`
- Check build logs in Railway dashboard

**Database connection error?**
- Verify MySQL service is running
- Check environment variables match Railway's MySQL variables
- Ensure schema.sql has been executed

**Frontend can't connect to backend?**
- Update API URL in `api-service.js`
- Check CORS settings in `server.js`
- Verify backend URL is correct

### Vercel Issues

**Frontend shows blank page?**
- Check Root Directory is `frontend/pages`
- Verify `index.html` exists in that directory
- Check Vercel build logs

**API calls failing?**
- Update API URL in `api-service.js`
- Check CORS allows Vercel domain
- Verify backend is running

---

## 💰 Free Tier Limits

### Railway
- **$5 free credit/month**
- Enough for:
  - 1 backend service
  - 1 MySQL database
  - 1 frontend service
- **Auto-sleeps** after inactivity (wakes on request)

### Vercel
- **Unlimited** for static sites
- **100GB bandwidth/month**
- **Unlimited** deployments
- Perfect for frontend hosting

---

## ✅ Deployment Checklist

- [ ] Code pushed to GitHub
- [ ] Railway account created
- [ ] Backend deployed to Railway
- [ ] MySQL database created on Railway
- [ ] Database schema executed
- [ ] Environment variables set
- [ ] Frontend deployed (Railway or Vercel)
- [ ] API URL updated in frontend
- [ ] CORS updated in backend
- [ ] Test login functionality
- [ ] Test API endpoints
- [ ] Test order creation

---

## 🎯 Quick Commands

### Railway CLI (Optional)
```bash
# Install Railway CLI
npm i -g @railway/cli

# Login
railway login

# Link project
railway link

# Deploy
railway up

# View logs
railway logs
```

### Git Commands
```bash
# After making changes
git add .
git commit -m "Update for deployment"
git push origin main

# Railway/Vercel auto-deploys on push!
```

---

## 📞 Need Help?

- **Railway Docs**: https://docs.railway.app
- **Vercel Docs**: https://vercel.com/docs
- **Railway Discord**: https://discord.gg/railway
- **Vercel Support**: https://vercel.com/support

---

**Both platforms are FREE and perfect for your project! 🚀**

**Recommended**: Start with **Railway** for everything (easiest), or use **Vercel for frontend + Railway for backend** (best performance).

