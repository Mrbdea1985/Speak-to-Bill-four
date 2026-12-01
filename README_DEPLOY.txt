SPEAKBUILD — NODE DEPLOY PACKAGE (REBUILD)

This ZIP is structured with package.json at the repository root so Render's Node runtime can find it.
It does NOT require Docker. There is no Dockerfile in this package.

RENDER SETTINGS (if creating the service manually):
- Language/Runtime: Node
- Root Directory: leave BLANK
- Build Command: npm install
- Start Command: npm start
- Instance: Free (if available in your account)
- Environment variable: SB_ACCESS_PASSWORD (use a long, unique password)

If Render's Blueprint deployment is available, render.yaml is included.

IMPORTANT STATUS:
This is a deployable Node packaging rebuild of the transition interface. It does not yet implement the actual
Sign in with ChatGPT DevKit integration. The Build and Repair actions are intentionally disabled in the source
baseline until that authorization flow is implemented and verified. This package does not use or ask for API keys.
The access password is a basic prototype gate, not full user account security.

FILES:
package.json, server.js, public/ (browser UI), render.yaml, .env.example,
CHATGPT_PLAN_CONNECTION_IMPLEMENTATION.md, README_DEPLOY.txt

For Render, upload/commit these files to the ROOT of the repository. Do not place them inside an extra nested folder.
