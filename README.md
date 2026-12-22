# Paywalley

One-page website offering booking deposits to salons. Plain HTML, with no build step.

## Deploy on Netlify

1. Add new project > Import an existing project > GitHub, then pick this repo.
2. Leave the build command empty. `netlify.toml` sets the publish folder.
3. Enable form detection under Forms, then redeploy.
4. Send a test request and check that it appears under Forms.
5. Add `paywalley.com` under Domain management and follow the DNS steps.

## Before going live

- Fill in every yellow `<mark>` in `privacy.html`, `terms.html` and `refunds.html`: legal name, address, contact email, governing law.
- Have a lawyer review the policies.
- Do not charge customers until deposits, reminders and refunds are built.
