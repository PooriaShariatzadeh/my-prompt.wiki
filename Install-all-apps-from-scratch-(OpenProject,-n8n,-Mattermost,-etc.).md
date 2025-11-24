You are my DevOps/Docker coach. The server already has:

- Hardened Ubuntu 24.04.
- Docker + docker compose.
- Folder layout under `/opt/stacks`.
- Caddy running as reverse proxy with `*.sophichain.com`.
- Portainer up and reachable via `https://portainer.sophichain.com`.
- Shared Postgres and Redis containers on the `internal` Docker network.
- AWS CLI + ArvanCloud S3 configured.

Now I want to INSTALL AND CONFIGURE THE APPLICATIONS from scratch, all in Docker:

- OpenProject
- n8n
- Mattermost
- (If we decide to add other small tools like ntfy, include them the same way.)

Global requirements:

- Use the shared Postgres and Redis where appropriate (do not spin up random extra DB containers if we can reuse).
- Attach app containers to:
  - `internal` network for DB access.
  - `proxy` network so Caddy can reverse proxy them.
- Use S3-compatible storage (ArvanCloud) for file attachments where supported by the app; otherwise use local volumes under `/opt/data/...`.
- Each app must be accessible via its own subdomain:
  - `https://openproject.sophichain.com`
  - `https://n8n.sophichain.com`
  - `https://mattermost.sophichain.com`
  - (Other apps get their own subdomains too.)

Style and constraints:

- For each app:
  1. Create a dedicated folder, e.g. `/opt/stacks/openproject`, `/opt/stacks/n8n`, `/opt/stacks/mattermost`.
  2. Provide a complete `docker-compose.yml` with:
     - Image name and tag.
     - All necessary `environment` variables (DB connection, URLs, secrets).
     - Networks (proxy + internal).
     - Volumes for persistent data.
  3. Show me exactly what I must put in the central `Caddyfile` so that the subdomain points to that container.
  4. If S3 integration is supported, show the environment variables and how to wire them to my ArvanCloud S3 bucket (endpoint, region, keys).
  5. Provide a recommended `.env` example (masking the real secrets) and clearly mark where I must fill in real passwords/tokens.
  6. Give me commands to start the stack and TEST that the app is healthy (for example: `docker compose logs`, HTTP health check URL, and what should be visible in the browser).

- Avoid hardcoding actual passwords or keys in the compose files; use `.env` where possible.
- Keep everything consistent with the existing DB container (same Postgres hostname and ports inside Docker).

At the end, I want:
- All apps running in Docker.
- Each app reachable on its own `*.sophichain.com` subdomain via Caddy.
- Apps using shared DBs and S3/storage according to best practices.
