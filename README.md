# CloudComputingProject
Our AWS Project for Intro to Cloud Computing

## Getting Started

```bash
cd chatroom
npm install
```

Start the development server:

```bash
npm run start
```

Then visit http://localhost:3000 to open the chat UI.

## Enabling the Bot

The bot feature calls OpenAI via `chatroom/index.js`. To turn it on:

1. Get an OpenAI API key with access to `gpt-4o`.
2. In `chatroom/`, create a `.env` file:
   ```
   OPENAI_API_KEY=sk-...
   ```
   You can also set the variable in the shell or host environment.
3. Restart `npm run start`. The server log shows `OpenAI API key not found` if the key is missing.

Bot messages are triggered when a user sends `@bot` followed by the prompt. The server saves both user and bot messages to DynamoDB using the `ChatMessages` table in `us-east-2`, so ensure your AWS credentials allow `PutItem` on that table.

Without a key, the chat UI still works; the server replies with “Bot is currently unavailable (missing API key)” whenever someone mentions `@bot`.
