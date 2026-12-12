# Nova AI Chatbot

Nova AI is a responsive AI assistant with a browser-based chat interface and a secure server-side API.

## Features

- Responsive dark interface for desktop and mobile
- Multi-turn conversations with recent chat history saved locally in the current browser
- Copy assistant responses
- Clear saved chat history
- Server-side OpenAI API integration; the API key is never sent to browser JavaScript
- Input validation, bounded conversation context, and friendly error handling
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

- `OPENAI_API_KEY` — your secret API key
- `OPENAI_MODEL` — optional model name; defaults to `gpt-4o-mini`

Redeploy after adding environment variables.

## Privacy and security

- Never put your API key in `index.html` or any browser-side JavaScript.
- Conversation history is stored in the browser's local storage on that device. It is not synced between devices and can be cleared from the sidebar.
- The server sends the recent conversation context to the configured AI provider to generate replies.
- API usage may incur charges under your API provider account.
- This starter does not include user accounts or cloud-saved chat history.
