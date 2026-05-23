# ⚡ Quick Start - Deploy in 5 Minutes

## Prerequisites
- GitHub account
- API keys (see below)

## 5-Minute Deploy to Render

### 1. Push to GitHub (2 min)
```bash
git init
git add .
git commit -m "Initial commit"
# Create repo on GitHub, then:
git remote add origin https://github.com/YOUR_USERNAME/nutri-app.git
git push -u origin main
```

### 2. Deploy Backend (2 min)
1. Go to https://render.com → Sign up (free)
2. New + → Web Service
3. Connect GitHub → Select repo
4. Settings:
   - Name: `nutri-backend`
   - Build: `cd server && npm install`
   - Start: `cd server && npm start`
5. Add Environment Variables:
   ```
   OPENAI_API_KEY=sk-...
   CLARIFAI_API_KEY=...
   EDAMAM_APP_ID=...
   EDAMAM_APP_KEY=...
   ```
6. Deploy → Copy URL (e.g., `https://nutri-backend.onrender.com`)

### 3. Deploy Frontend (1 min)
1. Render → New + → Static Site
2. Connect same repo
3. Settings:
   - Build: `cd client && npm install && npm run build`
   - Publish: `client/build`
4. Environment Variable:
   ```
   REACT_APP_API_URL=https://nutri-backend.onrender.com
   ```
5. Deploy → Done! 🎉

## Get API Keys (Free)

- **OpenAI**: https://platform.openai.com/api-keys
- **Clarifai**: https://www.clarifai.com/ (Account → API Keys)
- **Edamam**: https://developer.edamam.com/ (Create App → Nutrition API)

## That's It!

Your app is live at: `https://nutri-frontend.onrender.com`

Need help? Check `DEPLOYMENT.md` for detailed instructions.
