# ABEON Backend API

Standalone Node.js + Express 5 API server for ABEON (auth, MySQL persistence, Unsplash image proxy, OpenWeather proxy, and Gemini AI trip planning).

## Setup

```bash
npm install
cp .env.example .env
```

## Scripts

```bash
npm start      # Run production server (src/server.js)
npm run dev    # Run with --watch
npm test       # Run Node test suite (testing/*.test.js)
```

## Deploying to Vercel

`vercel.json` is preconfigured for `src/server.js`. Set the environment variables from `.env.example` (especially `CORS_ORIGIN` pointing to your frontend URL) in your Vercel project settings.
