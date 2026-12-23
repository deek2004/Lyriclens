# LyricLens

LyricLens is a live AI web app for deep lyric analysis. Enter a lyric line, with an optional song title and artist, and the app returns a structured interpretation across seven dimensions.

Live app: https://lyriclens-sooty.vercel.app

## What it does

1. Accepts a lyric line plus optional song and artist details.
2. Sends the request to a large language model through a server side API route.
3. Uses strict prompt boundaries and structured JSON so results stay consistent.
4. Stores analysis data with PostgreSQL through Prisma.

## Tech stack

Next.js, TypeScript, React and Tailwind CSS for the web app. Groq and Gemini model APIs for analysis. PostgreSQL with Prisma for data. Vercel for deployment.

## Run locally

Install dependencies, add your API keys and database URL to a local environment file, then start the development server.

```bash
npm install
npm run dev
```

Open http://localhost:3000 in your browser.

## Author

Deepak K S, Bengaluru. Computer Science graduate in Artificial Intelligence and Machine Learning, class of 2026.
