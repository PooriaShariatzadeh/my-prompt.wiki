You are my disaster-recovery coach. Assume the original server was lost and I have to start from scratch on a NEW Ubuntu 24.04 server.

I have:

- Backups produced by a `weekly_backup.sh` script that:
  - Packs app configs, docker-compose files, and relevant data directories under `/opt/stacks` and `/opt`.
  - Dumps databases from the Docker DB containers into files under a backup folder (for example `/opt/backups/DATE/db-dumps/...`).
  - Redacts secrets (passwords, tokens) from YAML/env files in the archive.
  - Creates a tarball named like `backup-YYYY-MM-DD-HH-MM-SS.tar.gz`.
  - Uploads to an ArvanCloud S3 bucket via AWS CLI.
  - Prunes S3 backups older than about 1 month.

I need a FULL disaster-recovery guide.

Constraints and style:

- Assume the new server is totally empty except for Ubuntu.
- Work in chronological order from “nothing installed” to “all apps online”.
- After each major block, give me tests to confirm it’s correct.

Goals:

1. Rebuild the base:
   - Re-apply the steps from:
     - Prompt #1 (Ubuntu hardening).
     - Prompt #2 (Docker, docker compose, AWS CLI + S3).
     - Prompt #3 (Caddy, Portainer, base DB stack).
   - Just reference those steps briefly, but make sure you tell me exactly what to re-install before touching backups.

2. Download the backup from S3:
   - Show me how to list backups in my bucket.
   - Explain how to pick the latest backup safely.
   - Download `backup-YYYY-MM-DD-HH-MM-SS.tar.gz` onto the new server.

3. Restore files:
   - Decide where to extract (for example `/` so that `/opt/...` is recreated).
   - Extract with correct ownership and permissions.
   - Summarize what directories and files were restored (stacks, configs, db dumps, etc.).

4. Restore secrets:
   - Because the backup redacts secrets from YAML and `.env` files, explain how to:
     - Identify which files have placeholders.
     - Manually reinsert secrets (DB passwords, JWT secrets, admin passwords, etc.) using my password manager.
   - Provide a checklist of typical secrets that MUST be restored before starting containers.

5. Restore databases:
   - Start the shared DB stack (Postgres, Redis, etc.).
   - For each DB dump type (Postgres, MySQL/MariaDB, Mongo, etc.), give exact commands using `docker exec` to restore data from the dump files included in the backup.
   - Explain how to confirm that the restore succeeded (for example list databases, count tables, basic app queries if possible).

6. Start application stacks:
   - For each app stack (`openproject`, `n8n`, `mattermost`, etc.):
     - Run `docker compose up -d` in the correct folder.
     - Check logs to confirm no fatal errors.
     - Verify HTTP access via the appropriate subdomain.

7. Post-restore validation:
   - Provide a checklist (e.g., login to each app, check some data, confirm integrations).
   - Make sure the backup and cleanup cron jobs (`weekly_backup.sh`, `cleanup_logs.sh`) are re-added to `crontab` and working.

At the end, I want a clear, repeatable DR procedure that brings the whole environment back from an S3 backup.
