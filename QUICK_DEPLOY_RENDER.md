# ⚡ Quick Render Deployment Checklist

## 🚀 Fast Track Deployment (5 Steps)

### 1️⃣ Push to GitHub
```bash
git init
git add .
git commit -m "Ready for Render deployment"
git remote add origin https://github.com/YOUR_USERNAME/pharmacy-store.git
git push -u origin main
```

### 2️⃣ Create Database on Render
- Dashboard → New + → PostgreSQL (or MySQL if available)
- Name: `pharmacy-store-db`
- Plan: Free
- Copy connection details

### 3️⃣ Deploy Backend
- Dashboard → New + → Web Service
- Connect GitHub repo
- Settings:
  - **Root Directory**: `backend`
  - **Build**: `npm install`
  - **Start**: `npm start`
- Environment Variables:
  ```
  NODE_ENV=production
  PORT=10000
  DB_HOST=(from database)
  DB_USER=(from database)
  DB_PASSWORD=(from database)
  DB_NAME=pharmacy_store
  DB_PORT=5432 (PostgreSQL) or 3306 (MySQL)
  JWT_SECRET=(generate random string)
  EMAIL_USER=your-email@gmail.com
  EMAIL_PASSWORD=your-app-password
  ```

### 4️⃣ Update Frontend API URL
- Edit `frontend/js/api-service.js`
- Line 13: Update with your backend URL
- Commit and push:
  ```bash
  git add frontend/js/api-service.js
  git commit -m "Update API URL"
  git push
  ```

### 5️⃣ Deploy Frontend
- Dashboard → New + → Static Site
- Connect GitHub repo
- Settings:
  - **Root Directory**: `frontend/pages`
  - **Publish Directory**: `frontend/pages`

### 6️⃣ Update CORS
- Edit `backend/server.js`
- Add frontend URL to `allowedOrigins`
- Commit and push

### 7️⃣ Run Database Schema
- Connect to database
- Run `backend/database/schema.sql`
- (Convert to PostgreSQL if needed)

---

## 🔗 Your URLs After Deployment

- **Backend**: `https://pharmacy-store-backend.onrender.com`
- **Frontend**: `https://pharmacy-store-frontend.onrender.com`
- **API Health**: `https://pharmacy-store-backend.onrender.com/health`

---

## ⚠️ Important Notes

1. **Database**: Render free tier offers PostgreSQL, not MySQL. You may need to:
   - Convert schema to PostgreSQL, OR
   - Use external MySQL (PlanetScale, Railway, Aiven)

2. **Cold Starts**: Free tier services spin down after 15 min inactivity. First request may be slow.

3. **Environment Variables**: Never commit `.env` files. Use Render's environment variables.

---

## 📖 Full Guide

See `RENDER_DEPLOYMENT_GUIDE.md` for detailed instructions.

