# IBRO AI — Personal assistant

A responsive browser chat app with a private Node.js server connection to the OpenAI Responses API.

## Requirements
- Node.js 20 or later
- An OpenAI API key for API access (API usage may be billed separately)

## Windows setup
1. Install Node.js from https://nodejs.org/ if it is not already installed.
2. Extract this ZIP to a folder such as `C:\IBRO-AI`.
3. Open that folder in File Explorer.
4. Click the folder address bar, type `cmd`, and press Enter.
5. Run: `npm install`
6. Copy `.env.example` and rename the copy to `.env`.
7. Open `.env` in Notepad and add your API key after `OPENAI_API_KEY=`.
8. Save the file. Do not share the key or upload the `.env` file.
9. The default model is `gpt-6.2-astra`; you can change it with `OPENAI_MODEL` if your API account has access to another model.
10. In the command window run: `npm start`
11. Open http://localhost:3000 in your browser. Visit `/health` to check whether the server sees the API key; this does not prove the key can make a successful API request.

## Notes
- The API key stays on the server in `.env`; it is not placed in browser code.
- Chat history is kept in the current page session only and is not saved to a database.
- Do not deploy this publicly without adding authentication, rate limits, and suitable privacy/security controls.
- Change the model in `server.js` if your API account uses a different available model.


## Security status

This starter adds a basic per-IP request throttle, but it is not sufficient for an unrestricted public launch. Add real user authentication, per-account quotas, abuse monitoring, and privacy controls before making the app public. Keep the API key only in the hosting provider's server-side environment variables. Never put it in `public/` or commit `.env`.
