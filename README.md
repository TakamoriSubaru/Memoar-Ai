# Memoar AI

An Indonesian chatbot companion for people entering retirement, with a friendly character called Kuku.

<!-- Add a screenshot or GIF here -->

## Features

- Warm, short replies in everyday Indonesian
- Several personas to talk to
- Conversations are kept in the browser
- The API key stays on the server

## Tech stack

Node.js 18+, Express, Groq API, HTML, CSS, JavaScript

## Technical highlights

- **Personality on the server.** The browser only sends a persona name, so prompts stay private: [`aiPersonality.js`](Backend/ai/aiPersonality.js)
- **Controlled context.** Input is checked and only the last 20 messages are sent: [`chat.js`](Backend/routes/chat.js)

## How to run

```bash
cd Backend
npm install
cp .env.example .env   # then put your Groq key in it
npm start
```

Open http://localhost:3000. Set `GROQ_MODEL` in `.env` to use another Groq model.

Memoar is a prototype and does not replace professional support.

## Licence

MIT. Made by Darryl Arief Tananjaya.
