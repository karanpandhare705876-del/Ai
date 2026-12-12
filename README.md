# Nova AI Chatbot

Nova AI is a responsive AI assistant with a browser-based chat interface and a server-side OpenAI API route.

## Features

- Responsive desktop and mobile chat interface
- Multi-turn conversations with recent context
- Local chat history saved in the current browser
- Open previous conversations and start new ones
- Copy assistant replies
- Prompt suggestions and Enter-to-send support (Shift+Enter for a new line)
- Server-side OpenAI API integration; the API key is never sent to browser JavaScript
- Input validation, bounded conversation context, and clearer error handling
- No frontend framework or build step required

## Run locally

1. Install Node.js and the Vercel CLI.
2. Create an `.env.local` file in the project root:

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

- `OPENAI_API_KEY` — your secret OpenAI API key
- `OPENAI_MODEL` — optional model name; defaults to `gpt-4o-mini`

Redeploy after adding or changing environment variables.

## Important notes

- Never put your API key in `index.html` or any browser-side JavaScript.
- API usage may incur charges under your OpenAI API account.
- Chat history is stored in the browser's local storage. It is not synced between devices and may be lost if browser data is cleared.
- This starter does not include user accounts, cloud-synced history, or production-grade rate limiting.
- AI responses can be incorrect; verify important information.
