# WebNext Jarvis

A self-hosted, cost-conscious automation hub for WebNextOnline and its digital workflows.

## Current setup
- Windows PC + Docker Desktop + WSL 2
- n8n Community Edition (self-hosted)
- Local URL during setup: http://localhost:5678
- Time zone: Asia/Karachi

## Goals
1. Create and review social-media content (captions, hashtags, SEO, creative briefs).
2. Human approval before publishing.
3. Schedule/publish only through supported platform APIs or approved integrations.
4. Collect analytics and send periodic summaries.
5. Automate WebNextOnline website tasks where safe and supported.

## Architecture
- **n8n**: workflow engine and scheduling.
- **AI provider**: local Ollama or a separately configured provider. No API credentials are committed.
- **Storage**: n8n persistent volume; optional Google Sheets/other integrations after credentials are configured.
- **Publishing**: platform integrations/API access; platform restrictions and account permissions apply.

## Run locally (Windows / Docker Desktop)
The current installation was started with `docker run`. To manage it, use Docker Desktop or PowerShell:
```powershell
docker ps
```
Open http://localhost:5678 once the `n8n` container is running.

## Compose deployment (fresh install / future migration)
1. Copy `.env.example` to `.env`.
2. Generate a secure encryption key (PowerShell):
   ```powershell
   [guid]::NewGuid().ToString() + [guid]::NewGuid().ToString()
   ```
   Put that value in `N8N_ENCRYPTION_KEY` in `.env`.
3. Run:
   ```powershell
   docker compose up -d
   ```
4. Open the configured URL. Keep the encryption key and backups private.

**Do not run this Compose setup alongside the current `n8n` container on port 5678 until migrating or stopping the existing container.** It is a deployment alternative, not an instruction to replace your working setup right now.

## Security
- Never commit passwords, API tokens, OAuth secrets, cookies, or private keys.
- Keep n8n private; do not expose it directly to the internet without HTTPS, authentication, and appropriate security controls.
- Keep approval gates before posting, deleting, sending messages, or making public changes.
- Back up the n8n data volume and encryption key together.

## Roadmap
- [ ] Verify current local n8n installation
- [ ] Set up secure backups
- [ ] Configure AI content-generation workflow
- [ ] Add approval step (manual)
- [ ] Connect accounts one by one, using official APIs/integrations
- [ ] Schedule publishing where permissions allow
- [ ] Add analytics/report workflow
- [ ] Assess current hosting type and plan a secure deployment

## Notes
This project is designed to start with free/self-hosted components. Some social-platform API features, third-party AI services, and hosting features may require approvals, limits, or paid plans.
