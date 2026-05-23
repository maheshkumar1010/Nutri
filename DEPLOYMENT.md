# 🚀 Quick Deployment Guide

## Fastest Way: Render.com (Recommended)

### Step 1: Push to GitHub
```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/yourusername/nutri-app.git
git push -u origin main
```

### Step 2: Deploy Backend on Render

1. Go to https://render.com and sign up (free)
2. Click **"New +"** → **"Web Service"**
3. Connect your GitHub account and select your repository
4. Fill in:
   - **Name**: `nutri-backend`
   - **Environment**: `Node`
   - **Build Command**: `cd server && npm install`
   - **Start Command**: `cd server && npm start`
   - **Plan**: Free
5. Click **"Advanced"** and add Environment Variables:
   ```
   NODE_ENV=production
   PORT=10000
   OPENAI_API_KEY=your-openai-key
   CLARIFAI_API_KEY=your-clarifai-key
   EDAMAM_APP_ID=your-edamam-id
   EDAMAM_APP_KEY=your-edamam-key
   ```
6. Click **"Create Web Service"**
7. Wait for deployment (2-3 minutes)
8. Copy your backend URL (e.g., `https://nutri-backend.onrender.com`)

### Step 3: Deploy Frontend on Render

1. In Render dashboard, click **"New +"** → **"Static Site"**
2. Connect your GitHub repository (same one)
3. Fill in:
   - **Name**: `nutri-frontend`
   - **Build Command**: `cd client && npm install && npm run build`
   - **Publish Directory**: `client/build`
4. Add Environment Variable:
   ```
   REACT_APP_API_URL=https://nutri-backend.onrender.com
   ```
   (Replace with your actual backend URL from Step 2)
5. Click **"Create Static Site"**
6. Wait for deployment (2-3 minutes)
7. Your app is live! 🎉

### Alternative: One-Click Deploy with Blueprint

If you have `render.yaml` in your repo:

1. Push code to GitHub
2. Go to Render → **"New +"** → **"Blueprint"**
3. Connect repository
4. Render will auto-detect the config
5. Add environment variables
6. Deploy both services at once!

## Get Your API Keys

### OpenAI API Key
1. Go to https://platform.openai.com/
2. Sign up/Login
3. Go to API Keys section
4. Create new secret key
5. Copy and use in environment variables

### Clarifai API Key
1. Go to https://www.clarifai.com/
2. Sign up for free account
3. Go to your account settings
4. Copy your API key
5. Use in environment variables

### Edamam API Keys
1. Go to https://developer.edamam.com/
2. Sign up for free account
3. Create a new application (Nutrition API)
4. Copy App ID and App Key
5. Use both in environment variables

## Troubleshooting

### Backend not connecting?
- Check environment variables are set correctly
- Verify API keys are valid
- Check Render logs for errors

### Frontend can't reach backend?
- Make sure `REACT_APP_API_URL` is set correctly
- Check backend URL is accessible (visit it in browser)
- Verify CORS is enabled (already done in code)

### Images not uploading?
- Check file size (max 10MB)
- Verify backend is running
- Check browser console for errors

## Other Deployment Options

See `README.md` for:
- Vercel + Railway
- Heroku
- Netlify
- And more!
