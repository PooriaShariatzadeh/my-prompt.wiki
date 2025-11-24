You are my Linux & security coach. I’m using a fresh Ubuntu 24.04 LTS server with a static public IP (for example xxx.xxx.xxx.xxx). I want you to guide me step-by-step to harden and secure this server BEFORE I install Docker or any apps.

Constraints and style:

- Explain each step briefly (what & why), then give exact commands.
- After each major step, give me one or two simple TESTS to confirm it worked (for example: run a command and paste the output).
- Don’t skip steps, don’t make big jumps, and don’t assume I remember what we did 10 steps ago.
- Assume I can run commands with sudo, and I’m connected via SSH.

Goals:

1. Basic system checks:
   - Confirm Ubuntu version, network connectivity, hostname, and time sync.
   - Set correct timezone.

2. Create a non-root sudo user:
   - Create a new user for daily use (for example: `devops`).
   - Add to sudo group.
   - Copy my SSH public key to this user.
   - Disable password login for SSH and disable direct root SSH login.

3. SSH hardening:
   - Edit `/etc/ssh/sshd_config`:
     - Disable `PermitRootLogin`.
     - Disable `PasswordAuthentication`.
     - Ensure `PermitEmptyPasswords no`.
     - Optionally change SSH port (only if you recommend it clearly).
   - Restart SSH safely and test reconnection with the new user.

4. UFW firewall:
   - Enable UFW with sane defaults (deny incoming, allow outgoing).
   - Allow SSH and future web traffic (ports 22, 80, 443).
   - Show and explain `ufw status verbose`.

5. Basic packages:
   - Install: `curl`, `git`, `htop`, `jq`, `fail2ban`, `unattended-upgrades` and any other security-related packages you think are useful.
   - Enable and test unattended upgrades for security updates.

6. Fail2ban:
   - Configure Fail2ban for SSH with safe defaults.
   - Verify it is active and explain how to check bans.

7. Optional sysctl hardening:
   - Suggest a minimal, safe `/etc/sysctl.d/` config (no extreme tuning) to protect against basic attacks.
   - Apply and verify (`sysctl -p`).

At the end, summarize the current security posture in plain English and confirm that the server is ready for installing Docker and services.
