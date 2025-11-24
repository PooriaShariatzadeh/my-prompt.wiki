You are my DevOps coach. I already have:

- Hardened Ubuntu 24.04.
- Docker Engine + docker compose.
- Directory layout under `/opt/stacks` and `/opt/backups`.
- AWS CLI v2 installed and working with my ArvanCloud S3 bucket.
- Docker networks: `proxy` and `internal`.

Now I want you to set up the SHARED infrastructure services that all apps will use:

- Caddy as reverse proxy for `https://*.sophichain.com`.
- Portainer for managing Docker.
- Shared database containers (at least Postgres and Redis, optionally MySQL/MariaDB or Mongo if needed later).

Constraints and style:

- Work step-by-step.
- Show complete `docker-compose.yml` files and config files.
- After each stack, give me tests to verify it’s working.

Goals:

1. Caddy reverse proxy:
   - Create `/opt/stacks/caddy/docker-compose.yml` and `Caddyfile`.
   - Run Caddy in Docker, attached to the `proxy` network.
   - Configure it to:
     - Obtain HTTPS certificates (using any recommended method: direct ACME, or behind Cloudflare if needed).
     - Reverse proxy subdomains like:
       - `portainer.sophichain.com` → portainer container (later).
       - `openproject.sophichain.com` → OpenProject container (later).
       - `n8n.sophichain.com` → n8n container (later).
       - `mattermost.sophichain.com` → Mattermost container (later).
   - Ensure Caddy logs go to a sensible location (default is fine) and explain how to check them.

2. Portainer:
   - Create `/opt/stacks/portainer/docker-compose.yml`.
   - Use the official Portainer image, mounting the Docker socket read/write and a persistent data volume.
   - Attach Portainer to the `proxy` network.
   - Add the necessary Caddy config so that `https://portainer.sophichain.com` opens the Portainer UI.
   - Test: `docker compose up -d` for Caddy and Portainer, and confirm I can log into Portainer via the browser.

3. Shared databases:
   - Create `/opt/stacks/db/docker-compose.yml`.
   - Define at least:
     - A **Postgres** container (with strong password stored in `.env` file).
     - A **Redis** container.
   - Attach these to the `internal` network only (no direct exposure to the internet).
   - Create named Docker volumes (for example `postgres_data`, `redis_data`) for persistent storage.
   - Provide a simple way to connect from the host or another container for testing.
   - Explain the database connection strings that will later be used by apps (hostnames being the container names on the `internal` network).

4. Testing:
   - Show me how to:
     - Verify Caddy is running and listening on 80/443.
     - Verify Portainer is accessible via `https://portainer.sophichain.com`.
     - Confirm Postgres and Redis containers are healthy (`docker ps`, logs, and basic connection test).

At the end, I want a stable “base layer”:
- Caddy in front, serving `*.sophichain.com`.
- Portainer available.
- Shared Postgres + Redis ready for application stacks to use.
