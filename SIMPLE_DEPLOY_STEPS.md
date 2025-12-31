# 🚀 Simple Deployment Steps - Railway or Vercel

## ⚡ Quick Answer: Both are FREE!

- **Railway**: $5 free credit/month (enough for your project)
- **Vercel**: Unlimited free for frontend

---

## 🎯 Option 1: Railway (Easiest - All in One Place)

### Step-by-Step:

#### 1️⃣ Push Code to GitHub
```bash
git init
git add .
git commit -m "Ready to deploy"
git remote add origin https://github.com/YOUR_USERNAME/pharmacy-store.git
git push -u origin main
```

#### 2️⃣ Deploy Backend
1. Go to **railway.app** → Sign up with GitHub
2. Click **"New Project"** → **"Deploy from GitHub repo"**
3. Select your repository
4. Railway auto-detects Node.js
5. Go to **Settings**:
   - **Root Directory**: `backend`
   - **Start Command**: `npm start`
6. Go to **Variables** tab → Add:
   ```
   JWT_SECRET=your-secret-key
   PORT=3000
   ```

#### 3️⃣ Add Database
1. In Railway project → Click **"+ New"** → **"Database"** → **"MySQL"**
2. Railway creates MySQL automatically
3. Go to MySQL service → **Variables** tab
4. Copy these values:
   - `MYSQLHOST`
   - `MYSQLUSER`
   - `MYSQLPASSWORD`
   - `MYSQLDATABASE`
   - `MYSQLPORT`
5. Go back to backend service → **Variables**
6. Add these:
   ```
   DB_HOST=${MYSQLHOST}
   DB_USER=${MYSQLUSER}
   DB_PASSWORD=${MYSQLPASSWORD}
   DB_NAME=${MYSQLDATABASE}
   DB_PORT=${MYSQLPORT}
   ```

#### 4️⃣ Run Database Schema
1. Click on MySQL service
2. Go to **"Connect"** or **"Data"** tab
3. Open MySQL console
4. Copy all content from `backend/database/schema.sql`
5. Paste and execute

#### 5️⃣ Get Backend URL
1. Backend service → **Settings** → **Generate Domain**
2. Copy URL: `https://your-backend.railway.app`

#### 6️⃣ Deploy Frontend
1. In Railway → **"+ New"** → **"GitHub Repo"** → Select same repo
2. **Settings**:
   - **Root Directory**: `frontend/pages`
   - **Start Command**: (leave empty or add simple server)
3. **Generate Domain** for frontend

#### 7️⃣ Update API URL
1. Edit `frontend/js/api-service.js`
2. Find this line:
   ```javascript
   return 'https://your-backend-url.railway.app/api';
   ```
3. Replace with your Railway backend URL
4. Commit and push:
   ```bash
   git add .
   git commit -m "Update API URL"
   git push
   ```

#### 8️⃣ Update CORS
1. Edit `backend/server.js`
2. Find CORS section, update:
   ```javascript
   app.use(cors({
       origin: ['https://your-frontend.railway.app'],
       credentials: true
   }));
   ```
3. Commit and push

#### ✅ Done! Your app is live on Railway!

---

## 🎯 Option 2: Vercel (Frontend) + Railway (Backend)

### Deploy Backend to Railway:
Follow **Steps 1-5** from Option 1 above.

### Deploy Frontend to Vercel:

#### 1️⃣ Go to Vercel
1. Visit **vercel.com** → Sign up with GitHub

#### 2️⃣ Import Project
1. Click **"Add New"** → **"Project"**
2. Import from GitHub → Select your repo
3. Settings:
   - **Framework Preset**: Other
   - **Root Directory**: `frontend/pages`
   - **Build Command**: (leave empty)
   - **Output Directory**: `.`
4. Click **"Deploy"**

#### 3️⃣ Get Vercel URL
- Vercel gives you: `https://pharmacy-store.vercel.app`

#### 4️⃣ Update API URL
1. Edit `frontend/js/api-service.js`
2. Update:
   ```javascript
   return 'https://your-backend.railway.app/api';
   ```
3. Commit and push → Vercel auto-redeploys

#### 5️⃣ Update CORS
1. Edit `backend/server.js`
2. Add Vercel URL to CORS:
   ```javascript
   app.use(cors({
       origin: [
           'https://pharmacy-store.vercel.app',
           'http://localhost:8000'
       ],
       credentials: true
   }));
   ```
3. Commit and push

#### ✅ Done! Frontend on Vercel, Backend on Railway!

---

## 📝 Environment Variables Quick Reference

### Railway Backend Variables:
```
JWT_SECRET=make-a-long-random-string-here
PORT=3000
DB_HOST=${MYSQLHOST}
DB_USER=${MYSQLUSER}
DB_PASSWORD=${MYSQLPASSWORD}
DB_NAME=${MYSQLDATABASE}
DB_PORT=${MYSQLPORT}
EMAIL_USER=your-email@gmail.com
EMAIL_PASSWORD=your-gmail-app-password
NODE_ENV=production
```

---

## 🔍 Where to Find Things in Railway

- **Backend URL**: Service → Settings → Generate Domain
- **Database Variables**: MySQL service → Variables tab
- **Logs**: Service → Deployments → Click deployment → View logs
- **Environment Variables**: Service → Variables tab

---

## ⚠️ Common Mistakes to Avoid

1. ❌ Forgetting to set Root Directory to `backend`
2. ❌ Not running `schema.sql` in database
3. ❌ Wrong API URL in frontend
4. ❌ CORS not updated with frontend URL
5. ❌ Database variables not set correctly

---

## ✅ Quick Test After Deployment

1. Visit your frontend URL
2. Try to sign up/login
3. Check browser console for errors
4. Test API: `https://your-backend.railway.app/api/health`

---

## 🆘 Still Stuck?

1. Check Railway logs: Service → Deployments → View logs
2. Check browser console for errors
3. Verify all environment variables are set
4. Make sure database schema is run
5. Verify API URL is correct in frontend

---

**Total Time: 15-20 minutes** ⏱️

**Both platforms are completely FREE for your project size!** 🎉

