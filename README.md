# 🍎 Nutri App - Food Nutrition Calculator with AI Chatbot

A full-stack web application that calculates nutrition information from food images and provides AI-powered nutrition advice through a chatbot.

## Features

- 📸 **Image-based Food Recognition**: Upload a photo of your food to identify it
- 📊 **Nutrition Analysis**: Get detailed calorie and nutrient information
- 🤖 **AI Chatbot**: Chat with an AI assistant about nutrition, calories, and whether to eat certain foods
- 🎨 **Modern UI**: Beautiful, responsive design with gradient backgrounds

## Tech Stack

### Backend
- Node.js with Express.js
- Multer for file uploads
- Clarifai API for food image recognition
- Edamam API for nutrition data
- OpenAI API for chatbot functionality

### Frontend
- React.js
- Axios for API calls
- React Icons
- Modern CSS with gradients and animations

## Setup Instructions

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn
- API keys for:
  - OpenAI (for chatbot)
  - Clarifai (for food recognition)
  - Edamam (for nutrition data)

### Installation

1. **Clone or navigate to the project directory**
   ```bash
   cd nutri
   ```

2. **Install all dependencies**
   ```bash
   npm run install-all
   ```

3. **Set up environment variables**
   
   Create a `.env` file in the `server` directory:
   ```bash
   cd server
   cp .env.example .env
   ```
   
   Edit `server/.env` and add your API keys:
   ```
   PORT=5000
   OPENAI_API_KEY=your-openai-api-key-here
   CLARIFAI_API_KEY=your-clarifai-api-key-here
   EDAMAM_APP_ID=your-edamam-app-id
   EDAMAM_APP_KEY=your-edamam-app-key
   ```

4. **Get API Keys**

   - **OpenAI**: Sign up at https://platform.openai.com/
   - **Clarifai**: Sign up at https://www.clarifai.com/ and get your API key
   - **Edamam**: Sign up at https://developer.edamam.com/ and create a Nutrition API application

### Running the Application

1. **Start both frontend and backend** (from root directory):
   ```bash
   npm run dev
   ```

   Or run them separately:
   
   **Backend** (from root or server directory):
   ```bash
   npm run server
   ```
   
   **Frontend** (from root or client directory):
   ```bash
   npm run client
   ```

2. **Access the application**
   - Frontend: http://localhost:3000
   - Backend API: http://localhost:5000

## Usage

1. **Analyze Food**:
   - Click "Choose Food Image" and select a photo of your food
   - Click "Analyze Food" to get nutrition information
   - View calories and detailed nutrient breakdown

2. **Chat with AI Assistant**:
   - Type your question in the chat input
   - Ask about nutrition, calories, or whether to eat certain foods
   - The AI will provide personalized advice based on your analyzed food

## Project Structure

```
nutri/
├── server/
│   ├── index.js          # Express server and API routes
│   ├── package.json      # Backend dependencies
│   └── .env.example      # Environment variables template
├── client/
│   ├── public/
│   │   └── index.html
│   ├── src/
│   │   ├── App.js        # Main app component
│   │   ├── components/
│   │   │   ├── FoodAnalyzer.js    # Food image upload and analysis
│   │   │   └── ChatBot.js         # AI chatbot interface
│   │   └── index.js
│   └── package.json      # Frontend dependencies
├── package.json          # Root package.json with scripts
└── README.md
```

## API Endpoints

- `POST /api/analyze-food` - Upload food image and get nutrition data
- `POST /api/chat` - Send message to AI chatbot
- `GET /api/health` - Health check endpoint

## Notes

- The app uses fallback responses if API keys are not configured
- Image uploads are limited to 10MB
- The chatbot uses GPT-3.5-turbo model
- Food recognition uses Clarifai's food-item-recognition model

## 🚀 Deploying Online

### Option 1: Render (Recommended - Free Tier Available)

Render can host both frontend and backend easily.

#### Backend Deployment:
1. Go to [Render.com](https://render.com) and sign up/login
2. Click "New +" → "Web Service"
3. Connect your GitHub repository
4. Configure:
   - **Name**: nutri-backend
   - **Environment**: Node
   - **Build Command**: `cd server && npm install`
   - **Start Command**: `cd server && npm start`
   - **Plan**: Free
5. Add Environment Variables:
   - `NODE_ENV` = `production`
   - `PORT` = `10000` (Render provides PORT automatically, but set this as fallback)
   - `OPENAI_API_KEY` = your OpenAI API key
   - `CLARIFAI_API_KEY` = your Clarifai API key
   - `EDAMAM_APP_ID` = your Edamam App ID
   - `EDAMAM_APP_KEY` = your Edamam App Key
6. Click "Create Web Service"
7. Copy the backend URL (e.g., `https://nutri-backend.onrender.com`)

#### Frontend Deployment:
1. In Render, click "New +" → "Static Site"
2. Connect your GitHub repository
3. Configure:
   - **Name**: nutri-frontend
   - **Build Command**: `cd client && npm install && npm run build`
   - **Publish Directory**: `client/build`
4. Add Environment Variable:
   - `REACT_APP_API_URL` = your backend URL from step above (e.g., `https://nutri-backend.onrender.com`)
5. Click "Create Static Site"
6. Your app will be live! 🎉

### Option 2: Vercel (Frontend) + Railway (Backend)

#### Backend on Railway:
1. Go to [Railway.app](https://railway.app) and sign up
2. Click "New Project" → "Deploy from GitHub repo"
3. Select your repository
4. Railway will auto-detect Node.js
5. Set Root Directory to `server`
6. Add Environment Variables in Railway dashboard:
   - `OPENAI_API_KEY`
   - `CLARIFAI_API_KEY`
   - `EDAMAM_APP_ID`
   - `EDAMAM_APP_KEY`
7. Deploy and copy the backend URL

#### Frontend on Vercel:
1. Go to [Vercel.com](https://vercel.com) and sign up
2. Click "New Project" → Import your GitHub repository
3. Configure:
   - **Framework Preset**: Create React App
   - **Root Directory**: `client`
   - **Build Command**: `npm run build`
   - **Output Directory**: `build`
4. Add Environment Variable:
   - `REACT_APP_API_URL` = your Railway backend URL
5. Deploy!

### Option 3: Heroku (Both Services)

#### Backend:
```bash
# Install Heroku CLI
heroku login
heroku create nutri-backend

# Set environment variables
heroku config:set OPENAI_API_KEY=your-key
heroku config:set CLARIFAI_API_KEY=your-key
heroku config:set EDAMAM_APP_ID=your-id
heroku config:set EDAMAM_APP_KEY=your-key

# Deploy
cd server
git init
git add .
git commit -m "Initial commit"
git push heroku main
```

#### Frontend:
```bash
heroku create nutri-frontend
heroku config:set REACT_APP_API_URL=https://nutri-backend.herokuapp.com

# Install buildpack
heroku buildpacks:set mars/create-react-app

# Deploy
cd client
git init
git add .
git commit -m "Initial commit"
git push heroku main
```

### Option 4: Netlify (Frontend) + Any Backend Host

1. Deploy backend using any of the above options
2. Go to [Netlify.com](https://netlify.com)
3. Click "New site from Git"
4. Connect repository
5. Build settings:
   - **Base directory**: `client`
   - **Build command**: `npm install && npm run build`
   - **Publish directory**: `client/build`
6. Add Environment Variable:
   - `REACT_APP_API_URL` = your backend URL
7. Deploy!

### Quick Deploy with Render (Easiest)

If you have a `render.yaml` file in your repo (already included):

1. Push your code to GitHub
2. Go to Render Dashboard
3. Click "New +" → "Blueprint"
4. Connect your GitHub repository
5. Render will automatically detect `render.yaml` and create both services
6. Add your environment variables in the Render dashboard
7. Deploy! Both services will be created automatically.

### Important Notes for Deployment:

- **CORS**: The backend already has CORS enabled for all origins. For production, you may want to restrict it to your frontend domain.
- **API Keys**: Never commit API keys to GitHub. Always use environment variables.
- **Free Tier Limits**: 
  - Render free tier: Services spin down after 15 minutes of inactivity
  - Railway free tier: Limited hours per month
  - Vercel: Generous free tier for frontend
- **Cold Starts**: Free tier services may have cold start delays (10-30 seconds) on first request after inactivity.

## License

MIT
