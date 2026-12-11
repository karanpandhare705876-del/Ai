# Nova AI Chatbot

A responsive AI chatbot starter with a clean chat interface and a server-side API route. The API key is kept on the server and is never exposed to browser JavaScript.

## Features

- Responsive desktop and mobile chat UI
- Multi-turn conversation context (latest 20 messages)
- Server-side OpenAI API integration
- Friendly error handling
- No frontend framework or build step required

## Run locally

1. Install Node.js and the Vercel CLI.
2. Add an `.env.local` file in the project root:

   ```env
   OPENAI_API_KEY=your_api_key_here
   OPENAI_MODEL=gpt-4o-mini
   ```

3. Run:

   ```bash
   npm run dev
   ```

4. Open the local URL printed by Vercel.

## Deploy

Import this repository into Vercel. In **Project Settings → Environment Variables**, add:

- `OPENAI_API_KEY` — your secret API key
- `OPENAI_MODEL` — optional model name; defaults to `gpt-4o-mini`

Redeploy after adding environment variables.

## Important

- Never put your API key in `index.html` or any browser-side JavaScript.
- API usage may incur charges under your API provider account.
- This starter does not include user accounts or cloud-saved chat history.
