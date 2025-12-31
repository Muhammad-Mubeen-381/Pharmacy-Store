# 🚀 Deployment Guide - Pharmacy Store Management System

This guide covers deploying your full-stack pharmacy store application to free hosting platforms.

## 🎯 Best Free Platforms for This Project

### Recommended Option: **Render.com** ⭐ (Best for Full-Stack)
- ✅ Free tier for backend (Node.js)
- ✅ Free tier for MySQL database
- ✅ Free tier for static frontend
- ✅ Easy deployment
- ✅ Automatic SSL certificates
- ✅ Free tier: 750 hours/month (enough for always-on)

### Alternative Options:
1. **Railway.app** - Great free tier, easy setup
2. **Vercel** (Frontend) + **PlanetScale** (Database) - Excellent combo
3. **Netlify** (Frontend) + **Railway** (Backend) - Good alternative

---

## 📋 Option 1: Deploy to Render.com (Recommended)

### Step 1: Prepare Your Code

1. **Create a `.gitignore` file** in the root directory:
```gitignore
node_modules/
.env
.DS_Store
*.log
```

2. **Update frontend API URL** in `frontend/js/api-service.js`:
```javascript
const API_BASE_URL = 'https://your-backend.onrender.com/api';
```

### Step 2: Deploy Backend to Render

1. **Push your code to GitHub:**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/yourusername/pharmacy-store.git
   git push -u origin main
   ```

2. **Go to [Render.com](https://render.com)** and sign up/login

3. **Create a New Web Service:**
   - Click "New +" → "Web Service"
   - Connect your GitHub repository
   - Select your repository

4. **Configure Backend Service:**
   - **Name**: `pharmacy-store-backend`
   - **Environment**: `Node`
   - **Build Command**: `cd backend && npm install`
   - **Start Command**: `cd backend && npm start`
   - **Root Directory**: Leave empty (or set to `backend`)

5. **Add Environment Variables:**
   Click "Environment" tab and add:
   ```
   DB_HOST=your-database-host
   DB_USER=your-database-user
   DB_PASSWORD=your-database-password
   DB_NAME=pharmacy_store
   DB_PORT=3306
   PORT=10000
   JWT_SECRET=your-secret-key-here
   EMAIL_USER=your-email@gmail.com
   EMAIL_PASSWORD=your-app-password
   ```

6. **Click "Create Web Service"**

### Step 3: Create MySQL Database on Render

1. **Create a New PostgreSQL/MySQL Service:**
   - Click "New +" → "PostgreSQL" (or MySQL if available)
   - **Name**: `pharmacy-store-db`
   - **Plan**: Free
   - Click "Create Database"

2. **Get Database Connection Details:**
   - Copy the **Internal Database URL** or individual connection details
   - Update your backend environment variables with these values

3. **Run Database Schema:**
   - Go to your database dashboard
   - Use the "Connect" option or run SQL commands
   - Copy and paste the contents of `backend/database/schema.sql`
   - Execute the script

4. **Seed Default Users:**
   - You'll need to run the seed script manually or create users via signup

### Step 4: Deploy Frontend to Render

1. **Create a New Static Site:**
   - Click "New +" → "Static Site"
   - Connect your GitHub repository
   - **Root Directory**: `frontend/pages`
   - **Build Command**: Leave empty (or `echo "No build needed"`)
   - **Publish Directory**: `frontend/pages`

2. **Add Environment Variable (if needed):**
   - You might need to update the API URL in your frontend code before deploying

3. **Click "Create Static Site"**

4. **Update Frontend API URL:**
   - After backend is deployed, update `frontend/js/api-service.js`:
   ```javascript
   const API_BASE_URL = 'https://pharmacy-store-backend.onrender.com/api';
   ```
   - Commit and push changes
   - Render will auto-deploy

### Step 5: Update CORS Settings

In `backend/server.js`, update CORS to allow your frontend URL:
```javascript
app.use(cors({
    origin: ['https://your-frontend.onrender.com', 'http://localhost:8000'],
    credentials: true
}));
```

---

## 📋 Option 2: Deploy to Railway.app

### Step 1: Deploy Backend

1. **Go to [Railway.app](https://railway.app)** and sign up/login

2. **Create New Project:**
   - Click "New Project"
   - Select "Deploy from GitHub repo"
   - Connect your repository

3. **Configure Service:**
   - Railway will auto-detect Node.js
   - Set **Root Directory** to `backend`
   - Set **Start Command** to `npm start`

4. **Add Environment Variables:**
   - Go to "Variables" tab
   - Add all your `.env` variables

5. **Add MySQL Database:**
   - Click "New" → "Database" → "MySQL"
   - Railway will create a MySQL database
   - Copy connection details to your environment variables

6. **Run Database Schema:**
   - Use Railway's MySQL console or connect via MySQL client
   - Run `backend/database/schema.sql`

### Step 2: Deploy Frontend

1. **Create New Service:**
   - Click "New" → "GitHub Repo"
   - Select your repository

2. **Configure:**
   - Set **Root Directory** to `frontend/pages`
   - Railway will serve it as a static site

---

## 📋 Option 3: Vercel (Frontend) + PlanetScale (Database)

### Deploy Frontend to Vercel

1. **Go to [Vercel.com](https://vercel.com)** and sign up

2. **Import Project:**
   - Click "Add New" → "Project"
   - Import from GitHub
   - **Root Directory**: `frontend/pages`
   - **Framework Preset**: Other
   - Click "Deploy"

3. **Update API URL:**
   - After deployment, update `frontend/js/api-service.js` with your backend URL

### Deploy Backend to Railway/Render

Follow Option 1 or 2 for backend deployment.

### Use PlanetScale for Database

1. **Go to [PlanetScale.com](https://planetscale.com)** and sign up

2. **Create Database:**
   - Click "Create database"
   - Name: `pharmacy_store`
   - Region: Choose closest

3. **Get Connection String:**
   - Go to "Connect" → "Connect with"
   - Copy the connection string
   - Update your backend environment variables

4. **Run Schema:**
   - Use PlanetScale's web console or CLI
   - Run your `schema.sql` file

---

## 🔧 Important Configuration Changes

### 1. Update Backend CORS
```javascript
// backend/server.js
app.use(cors({
    origin: [
        'https://your-frontend-url.com',
        'http://localhost:8000' // for local development
    ],
    credentials: true
}));
```

### 2. Update Frontend API URL
```javascript
// frontend/js/api-service.js
const API_BASE_URL = 'https://your-backend-url.com/api';
```

### 3. Environment Variables for Production

Create these in your hosting platform:
```
DB_HOST=your-database-host
DB_USER=your-database-user
DB_PASSWORD=your-database-password
DB_NAME=pharmacy_store
DB_PORT=3306
PORT=10000 (or platform's assigned port)
JWT_SECRET=your-strong-secret-key-here
EMAIL_USER=your-email@gmail.com
EMAIL_PASSWORD=your-app-password
NODE_ENV=production
```

---

## 📝 Post-Deployment Checklist

- [ ] Backend is deployed and running
- [ ] Database is created and schema is executed
- [ ] Environment variables are set
- [ ] Frontend is deployed
- [ ] Frontend API URL is updated
- [ ] CORS is configured correctly
- [ ] Default users are created (run seed script or signup)
- [ ] SSL certificates are active (automatic on most platforms)
- [ ] Test login functionality
- [ ] Test API endpoints
- [ ] Test order creation

---

## 🆘 Troubleshooting

### Backend won't start
- Check environment variables are set correctly
- Verify database connection details
- Check build logs for errors

### Database connection errors
- Verify database is running
- Check connection string format
- Ensure database exists and schema is run

### CORS errors
- Update CORS settings to include your frontend URL
- Check browser console for specific errors

### Frontend can't connect to backend
- Verify backend URL in `api-service.js`
- Check backend is running and accessible
- Verify CORS settings

---

## 🎯 Quick Deploy Commands

### Render.com
```bash
# 1. Push to GitHub
git add .
git commit -m "Ready for deployment"
git push origin main

# 2. Then configure on Render dashboard
```

### Railway.app
```bash
# 1. Install Railway CLI (optional)
npm i -g @railway/cli

# 2. Login
railway login

# 3. Initialize
railway init

# 4. Deploy
railway up
```

---

## 💡 Tips

1. **Free Tier Limits:**
   - Render: 750 hours/month (enough for always-on)
   - Railway: $5 free credit/month
   - Vercel: Unlimited for static sites
   - PlanetScale: Free tier available

2. **Database Backups:**
   - Most platforms offer automatic backups
   - Export your database regularly

3. **Monitoring:**
   - Use platform's built-in monitoring
   - Set up error alerts

4. **Custom Domain:**
   - Most platforms allow custom domains
   - Update CORS and API URLs accordingly

---

## 📞 Need Help?

- Render Documentation: https://render.com/docs
- Railway Documentation: https://docs.railway.app
- Vercel Documentation: https://vercel.com/docs

---

**Good luck with your deployment! 🚀**

