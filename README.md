# AI-UNK Hub

Public hub for the AI-UNK Agentic Mentor platform, deployed to
https://ai-unk.com/.

The static site lives in `site/`. GitHub Actions verifies it and publishes
only that folder to the `deploy` branch. Spaceship pulls the deploy branch
every 5 minutes and syncs it into the `ai-unk.com` document root.

The full multi-tenant platform is not hosted here. It remains planned for a
VPS at `app.ai-unk.com`.
