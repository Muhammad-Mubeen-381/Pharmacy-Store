# 🚀 Quick Start: Deploy Your Pharmacy Store in 10 Minutes

This is a condensed version of the complete deployment guide. Follow these steps to get your website online quickly.

---

## Step 1: Create GitHub Repository (2 minutes)

1. **Go to GitHub.com** → Sign in/Sign up
2. **Create New Repository**:
   - Click **"+"** → **"New repository"**
   - Name: `pharmacy-store`
   - Click **"Create repository"**

3. **Push Your Code**:
```bash
cd C:\Users\User\Desktop\Pharmacy_Store
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/pharmacy-store.git
git push -u origin main
```

---

## Step 2: Deploy Database on Render (3 minutes)

1. **Go to [render.com](https://render.com)** → Sign up with GitHub
2. **Create Database**:
   - Click **"New +"** → **"PostgreSQL"** (free tier)
   - Name: `pharmacy-store-db`
   - Plan: **Free**
   - Click **"Create Database"**
3. **Copy Connection Details** (you'll need these next)
4. **Run Schema**:
   - Click on your database → **"Connect"**
   - Open SQL console
   - Copy/paste contents of `backend/database/schema.sql`
   - Execute

---

## Step 3: Deploy Backend on Render (3 minutes)

1. **Create Web Service**:
   - Click **"New +"** → **"Web Service"**
   - Connect GitHub → Select `pharmacy-store` repo
   
2. **Configure**:
   - Name: `pharmacy-store-backend`
   - Root Directory: `backend`
   - Build Command: `npm install`
   - Start Command: `npm start`
   - Plan: **Free**

3. **Add Environment Variables**:
   - Click **"Advanced"** → Add these:
   ```
   DB_HOST=<from-database-connection>
   DB_USER=<from-database-connection>
   DB_PASSWORD=<from-database-connection>
   DB_NAME=pharmacy_store
   DB_PORT=5432
   PORT=10000
   NODE_ENV=production
   JWT_SECRET=<generate-random-string>
   EMAIL_USER=your-email@gmail.com
   EMAIL_PASS=your-app-password
   FRONTEND_URL=https://pharmacy-store-frontend.onrender.com
   ```

4. **Generate JWT Secret**:
```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

5. **Click "Create Web Service"** → Wait for deployment

6. **Save Your Backend URL**: `https://pharmacy-store-backend.onrender.com`

---

## Step 4: Deploy Frontend (2 minutes)

1. **Update API URL**:
   - Edit `frontend/js/api-service.js`
   - Line 11: Change to your backend URL:
   ```javascript
   const productionApiUrl = 'https://pharmacy-store-backend.onrender.com/api';
   ```
   - Commit and push:
   ```bash
   git add frontend/js/api-service.js
   git commit -m "Update API URL for production"
   git push
   ```

2. **Deploy Frontend**:
   - In Render: **"New +"** → **"Static Site"**
   - Connect GitHub repo
   - Root Directory: `frontend/pages`
   - Publish Directory: `frontend/pages`
   - Click **"Create Static Site"**

3. **Save Frontend URL**: `https://pharmacy-store-frontend.onrender.com`

---

## Step 5: Connect Everything (2 minutes)

1. **Update Backend CORS**:
   - Edit `backend/server.js`
   - Find `allowedOrigins` array
   - Add your frontend URL:
   ```javascript
   'https://pharmacy-store-frontend.onrender.com'
   ```

2. **Commit and Push**:
```bash
git add backend/server.js
git commit -m "Update CORS for production"
git push
```

3. **Update Backend Environment**:
   - In Render backend dashboard → **"Environment"** tab
   - Update `FRONTEND_URL` to your frontend URL
   - Save (auto-redeploys)

---

## ✅ Test Your Deployment

1. **Backend Health Check**:
   - Visit: `https://pharmacy-store-backend.onrender.com/health`
   - Should show: `{"status":"OK"}`

2. **Frontend**:
   - Visit: `https://pharmacy-store-frontend.onrender.com`
   - Try signing up a new user
   - Check browser console (F12) for errors

---

## 🎉 Done! Your Website is Live!

**Your URLs:**
- Frontend: `https://pharmacy-store-frontend.onrender.com`
- Backend API: `https://pharmacy-store-backend.onrender.com/api`

**Next Steps:**
- Create admin/user accounts via signup
- Test all features
- Share your website URL!

---

## ⚠️ Troubleshooting

**Backend won't start?**
- Check logs in Render dashboard
- Verify all environment variables are set
- Check database connection details

**CORS errors?**
- Update CORS in `backend/server.js`
- Verify frontend URL is correct

**Database errors?**
- Verify schema was executed
- Check database credentials in environment variables

---

**For detailed instructions, see `COMPLETE_DEPLOYMENT_GUIDE.md`**

