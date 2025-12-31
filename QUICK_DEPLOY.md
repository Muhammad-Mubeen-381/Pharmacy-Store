# ⚡ Quick Deployment Guide

## 🎯 Best Free Platform: **Render.com**

### Why Render?
- ✅ Free backend hosting (Node.js)
- ✅ Free MySQL database
- ✅ Free static site hosting
- ✅ Automatic SSL
- ✅ Easy setup

---

## 🚀 5-Minute Deployment Steps

### 1. Push Code to GitHub (2 min)
```bash
git init
git add .
git commit -m "Ready for deployment"
git remote add origin https://github.com/YOUR_USERNAME/pharmacy-store.git
git push -u origin main
```

### 2. Deploy Backend on Render (3 min)

1. Go to [render.com](https://render.com) → Sign up
2. Click "New +" → "Web Service"
3. Connect GitHub → Select your repo
4. Settings:
   - **Name**: `pharmacy-backend`
   - **Root Directory**: `backend`
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`
5. Add Environment Variables:
   ```
   PORT=10000
   JWT_SECRET=your-secret-key
   DB_HOST=localhost (will update after DB creation)
   DB_USER=your-user
   DB_PASSWORD=your-password
   DB_NAME=pharmacy_store
   DB_PORT=3306
   ```
6. Click "Create Web Service"

### 3. Create Database on Render (2 min)

1. Click "New +" → "PostgreSQL" (or MySQL)
2. Name: `pharmacy-db`
3. Copy connection details
4. Update backend environment variables with DB details
5. Run `schema.sql` in database console

### 4. Deploy Frontend on Render (2 min)

1. Click "New +" → "Static Site"
2. Connect GitHub → Select repo
3. Settings:
   - **Root Directory**: `frontend/pages`
   - **Build Command**: (leave empty)
4. Update `frontend/js/api-service.js`:
   ```javascript
   const API_BASE_URL = 'https://pharmacy-backend.onrender.com/api';
   ```
5. Commit and push → Auto-deploys

### 5. Update CORS (1 min)

In `backend/server.js`:
```javascript
app.use(cors({
    origin: ['https://your-frontend.onrender.com'],
    credentials: true
}));
```

---

## ✅ Done! Your app is live!

**Backend URL**: `https://pharmacy-backend.onrender.com`  
**Frontend URL**: `https://pharmacy-frontend.onrender.com`

---

## 🔄 Alternative: Railway.app (Even Easier)

1. Go to [railway.app](https://railway.app)
2. "New Project" → "Deploy from GitHub"
3. Select repo → Railway auto-detects everything
4. Add MySQL database → Done!

---

## 📝 Environment Variables Checklist

```
✅ DB_HOST
✅ DB_USER
✅ DB_PASSWORD
✅ DB_NAME
✅ DB_PORT
✅ PORT
✅ JWT_SECRET
✅ EMAIL_USER (optional)
✅ EMAIL_PASSWORD (optional)
```

---

## 🆘 Common Issues

**Backend won't start?**
→ Check environment variables are set

**Database error?**
→ Run schema.sql in database console

**CORS error?**
→ Update CORS in server.js with frontend URL

**Frontend can't connect?**
→ Update API_BASE_URL in api-service.js

---

**Total Time: ~10 minutes** ⏱️

