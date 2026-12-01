# SpeakBuild ChatGPT Login Add-on (No API Key)

This add-on provides a local OAuth bridge for the official **Sign in with ChatGPT open-source client flow**, including PKCE, state/nonce checks, ID-token verification, account credential storage, and an optional ChatGPT plan-use permission request. It does not ask for an email/password, API key, or session cookie.

## Quick start (local runtime)
1. Install Node.js 20 or newer.
2. Unzip this package into a folder.
3. In that folder, run `npm install`.
4. Run `npm start`.
5. A browser opens to OpenAI's sign-in page. Sign in and review/approve the permissions.
6. After successful authorization, the local bridge saves the account record in `~/.config/speakbuild-chatgpt/accounts.json` with restrictive file permissions.

## Important integration boundary
The OAuth bridge is a **local user-controlled runtime**, not a hosted credential collection service. Do not copy token files into GitHub, a shared server, or logs. This bridge handles sign-in and stores credentials, but the SpeakBuild application still needs to integrate with the approved inference/runtime module before it can make AI requests. Token refresh, multi-account UI, account removal, inference streaming, and consent/usage UI are identified as integration work in `docs/INTEGRATION_NOTES.md`.

## No API keys
The package has no API-key input or OpenAI API key configuration. It uses the official OpenAI OAuth token flow documented for open-source clients.
