# Consilium.ai

AI-powered career consultation website. Get personalized career guidance, resume analysis, and career roadmaps powered by Google Gemini.

## Features

- **AI Career Chat** — Talk to your AI career consultant for personalized career advice
- **Resume Analyzer** — Get AI-powered feedback and scoring on your resume
- **Career Roadmap** — Step-by-step learning paths for Data Scientist, Software Engineer, UX/UI Designer, and Product Manager
- **Landing Page** — Features, pricing, and how it works

## Tech Stack

- Frontend: HTML5, Tailwind CSS, vanilla JavaScript
- Backend: Node.js, Express
- AI: Google Gemini API (via server-side proxy)

## Project Structure

```
consilium.ai/
├── index.html              # Landing page
├── server.js               # Express backend (Gemini API proxy)
├── package.json            # Node.js dependencies
├── .env.example            # Environment variables template
├── README.md               # This file
├── assets/
│   └── css/style.css       # Custom styles
└── pages/
    ├── chat.html           # AI career chat interface
    ├── resume.html         # Resume analyzer
    └── roadmap.html        # Career roadmap builder
```

## Local Development

1. Clone the repo:
   ```bash
   git clone https://github.com/YOUR_USERNAME/consilium.ai.git
   cd consilium.ai
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Set up environment variables:
   ```bash
   cp .env.example .env
   # Edit .env and add your Gemini API key
   ```

4. Get a Gemini API key from [Google AI Studio](https://aistudio.google.com/app/apikey)

5. Start the server:
   ```bash
   npm start
   ```

6. Open `http://localhost:3000` in your browser

## Security

The Gemini API key is stored server-side in `.env` and never exposed to the frontend. All AI requests go through `/api/chat` on your backend.

## Deploy

- **Backend**: Render, Railway, or Fly.io (Node.js)
- **Frontend**: Vercel or Netlify (static hosting)

## License

MIT
