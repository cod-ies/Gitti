# Gitti's Waldwirtschaft

Modern landing page for a German forest restaurant with an AI-powered chat assistant built on Claude.

## Features

- Full-screen hero with animated forest atmosphere
- Interactive menu with category tabs
- AI chat assistant (powered by Claude Haiku) — answers questions about the restaurant in German and English
- Reservation form
- Gallery, testimonials, hours & contact sections
- Fully responsive (mobile-first)

## Stack

- **Frontend**: Vanilla HTML/CSS/JS, Google Fonts
- **Backend**: Node.js + Express
- **AI**: Anthropic Claude Haiku with prompt caching

## Setup

```bash
# Install dependencies
npm install

# Copy environment file and add your API key
cp .env.example .env
# Edit .env and set ANTHROPIC_API_KEY

# Start the server
npm start
```

Open [http://localhost:3000](http://localhost:3000).

## Development

```bash
npm run dev   # auto-restarts on file changes
```
