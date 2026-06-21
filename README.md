# Ask Anything

A clean, real-time Q&A chatbot that answers using live Google search results via the Zenserp API.

## Features
- Conversational chat interface with message bubbles
- Every answer is grounded in real-time search results (not hallucinated knowledge)
- Natural 1–2 sentence synthesis (no raw snippet dumping)
- Clickable sources shown below each answer
- Typing indicator + auto-scroll
- Chat history persists in your browser (session only)
- Graceful fallbacks for rate limits, empty results, or network errors
- Fully responsive dark mode UI
- Backend proxy (API key never exposed to the browser)

## Getting Started (Development)

1. **Install dependencies**
   ```bash
   npm install
   ```

2. **(Recommended) Set your Zenserp API key**
   Create a `.env.local` file:

   ```env
   ZENSERP_API_KEY=8649a3c0-6d21-11f1-b6c5-a119fbc216b4
   ```

   The app already contains a fallback key (used if env is not present).

3. **Run the development server**
   ```bash
   npm run dev
   ```

4. Open [http://localhost:3000](http://localhost:3000)

## How it works
- User submits a question in the browser
- Next.js API route (`/api/ask`) receives the request
- Server calls `https://app.zenserp.com/api/v2/search` with the `apikey` header
- It fetches the `organic` results
- A lightweight synthesizer turns the top descriptions into a natural sentence or two
- Sources (title + link) are returned and shown below the answer

## Production / Deploy

### Vercel (recommended)
1. Push the project to GitHub
2. Import the repo on [vercel.com](https://vercel.com)
3. Add the environment variable:
   - `ZENSERP_API_KEY` = your key
4. Deploy

Vercel automatically handles the serverless API route.

### Other platforms
Any Node host that supports Next.js (Netlify, Railway, Fly.io, etc.) works. Set the env variable.

## API Notes
- The Zenserp call happens **only on the server**.
- The provided API key is included for convenience. For production use, consider getting your own key at https://app.zenserp.com
- Rate limiting / quota issues from Zenserp are handled with friendly messages.

## Project Structure
```
app/
├── api/
│   └── ask/
│       └── route.ts     ← Backend proxy + synthesis logic
├── globals.css
├── layout.tsx
└── page.tsx             ← Chat UI
```

## Error handling
- Empty / too-short queries → inline prompt
- 429 (rate limit) → "We've hit the search rate limit..."
- No useful organic results → friendly "no current results" message
- Network / other errors → graceful fallback message

Enjoy asking anything!
