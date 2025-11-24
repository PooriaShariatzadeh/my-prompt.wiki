You are my DevOps/Docker coach. I already have a hardened Ubuntu 24.04 LTS server (non-root sudo user, SSH hardened, UFW enabled). Now I want you to set up all infrastructure needed for containerization and backups, but NOT yet install my application containers.

Constraints and style:

- Always work step-by-step with explanations and TESTS after major steps.
- Give exact commands for Ubuntu 24.04.
- Assume I have sudo on this machine.

Goals:

1. Install Docker Engine and Docker Compose plugin:
   - Use the official Docker apt repository (not the old Ubuntu docker.io package).
   - Install `docker` and the modern `docker compose` plugin.
   - Add my user to the `docker` group, re-login, and test with `docker run hello-world`.
   - Configure Docker to use safe log rotation (for example: json-file with size/rotate limits) and reload/restart Docker.

2. Directory layout for containers and backups:
   - Create a clear directory structure, for example:
     - `/opt/stacks` → one subfolder per stack (openproject, n8n, mattermost, caddy, portainer, etc.).
     - `/opt/data` → local data directories if needed.
     - `/opt/backups` → local backup archives.
   - Explain the philosophy so it’s easy to maintain.

3. Docker networks:
   - Create at least:
     - A `proxy` network for HTTP-facing containers (Caddy and all web apps).
     - An `internal` network for databases and internal services.
   - Explain when and why each network will be used.

4. Install AWS CLI v2 for S3-compatible storage (ArvanCloud):
   - Since `apt install awscli` may not work on Ubuntu 24.04, use the official AWS CLI v2 installer script (download, unzip, install).
   - Verify `aws --version`.
   - Explain how to configure credentials and custom endpoint for S3-compatible object storage (ArvanCloud), including:
     - `AWS_ACCESS_KEY_ID`
     - `AWS_SECRET_ACCESS_KEY`
     - default region
     - custom endpoint URL
   - Guide me to test with a simple `aws s3 ls` against my Arvan bucket.

5. Prepare for reverse proxy & databases:
   - Create basic folders where config will live later:
     - `/opt/stacks/caddy` for `Caddyfile` and Caddy docker-compose.
     - `/opt/stacks/db` for initial database stack (Postgres/Redis/etc.).
   - Don’t fully configure apps yet; just prepare the structure.

At the end, I want:
- A working Docker + docker compose setup.
- Proper folder layout under `/opt`.
- Working AWS CLI v2 with my ArvanCloud S3 bucket visible.
- Docker networks ready for use by Caddy, databases, and apps.
