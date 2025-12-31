# ✅ Deployment Checklist

Use this checklist to ensure you complete all steps for deploying your Pharmacy Store website.

## 📋 Pre-Deployment

- [ ] Code is tested and working locally
- [ ] All sensitive data is removed from code (passwords, API keys)
- [ ] `.gitignore` file includes `.env` and `node_modules`
- [ ] GitHub account created

## 🔧 Step 1: GitHub Repository

- [ ] GitHub repository created
- [ ] Git initialized in project folder
- [ ] Code committed to Git
- [ ] Code pushed to GitHub
- [ ] Repository is accessible on GitHub

## 💾 Step 2: Database Setup

- [ ] Database hosting account created (Render/PlanetScale/Railway)
- [ ] Database created
- [ ] Database connection details saved
- [ ] Database schema (`schema.sql`) executed
- [ ] Database tables verified (users, medicines, orders, etc.)
- [ ] Default users created (optional, via seed script)

## ⚙️ Step 3: Backend Deployment

- [ ] Backend hosting account created (Render/Railway)
- [ ] Backend service created
- [ ] GitHub repository connected
- [ ] Root directory set to `backend`
- [ ] Build command: `npm install`
- [ ] Start command: `npm start`
- [ ] Environment variables configured:
  - [ ] `DB_HOST`
  - [ ] `DB_USER`
  - [ ] `DB_PASSWORD`
  - [ ] `DB_NAME`
  - [ ] `DB_PORT`
  - [ ] `PORT` (10000 for Render)
  - [ ] `NODE_ENV=production`
  - [ ] `JWT_SECRET` (strong random string)
  - [ ] `EMAIL_USER`
  - [ ] `EMAIL_PASS`
  - [ ] `FRONTEND_URL`
- [ ] Backend deployed successfully
- [ ] Backend URL saved: `https://your-backend.onrender.com`
- [ ] Health check works: `/health` endpoint responds
- [ ] Database connection verified in logs

## 🎨 Step 4: Frontend Deployment

- [ ] Frontend API URL updated in `frontend/js/api-service.js`
- [ ] Production API URL set correctly
- [ ] Changes committed and pushed to GitHub
- [ ] Frontend hosting setup (Render/Vercel)
- [ ] Static site/service created
- [ ] Root directory set to `frontend/pages`
- [ ] Frontend deployed successfully
- [ ] Frontend URL saved: `https://your-frontend.onrender.com`
- [ ] Frontend loads in browser

## 🔗 Step 5: Connect Services

- [ ] Backend CORS updated in `backend/server.js`
- [ ] Frontend URL added to allowed origins
- [ ] Changes committed and pushed
- [ ] Backend redeployed with new CORS settings
- [ ] `FRONTEND_URL` environment variable updated in backend
- [ ] Backend redeployed with updated environment variable

## 🧪 Step 6: Testing

- [ ] Frontend loads correctly
- [ ] User signup works
- [ ] User login works
- [ ] Admin login works
- [ ] Medicines display correctly
- [ ] Categories display correctly
- [ ] Add to cart works
- [ ] View cart works
- [ ] Checkout process works
- [ ] Order creation works
- [ ] Database records created correctly
- [ ] API calls working (check browser console)
- [ ] No CORS errors in browser console
- [ ] No 404 errors
- [ ] No 500 errors

## 🔒 Step 7: Security & Configuration

- [ ] Default passwords changed
- [ ] Strong JWT secret generated and set
- [ ] Environment variables secured (not in code)
- [ ] `.env` file not committed to Git
- [ ] HTTPS enabled (automatic on most platforms)
- [ ] Database credentials secured

## 📝 Step 8: Documentation

- [ ] Deployment URLs documented
- [ ] Credentials stored securely (password manager)
- [ ] Deployment guide reviewed
- [ ] Team members have access (if applicable)

## 🚀 Post-Deployment

- [ ] Monitor application logs
- [ ] Set up error alerts (if available)
- [ ] Test all major features
- [ ] Verify database backups (if available)
- [ ] Document any custom configurations
- [ ] Share URLs with team/users

## 🎯 Optional Enhancements

- [ ] Custom domain configured
- [ ] SSL certificate verified
- [ ] CDN configured (if needed)
- [ ] Analytics setup
- [ ] Error monitoring setup
- [ ] Performance optimization

---

## 📞 Quick Reference

**Your URLs:**
- Frontend: `https://__________________.onrender.com`
- Backend: `https://__________________.onrender.com`
- API Health: `https://__________________.onrender.com/health`
- Database: (check hosting dashboard)

**Important Credentials:**
- Database Host: `__________________`
- Database User: `__________________`
- Database Password: `__________________` (save securely!)
- JWT Secret: `__________________` (save securely!)

---

## ✅ Deployment Complete!

Once all items are checked, your website is live and accessible worldwide! 🎉

**Next Steps:**
1. Share your website URL
2. Monitor for any issues
3. Gather user feedback
4. Plan improvements

---

**Last Updated:** Check items as you complete each step to track your progress!

