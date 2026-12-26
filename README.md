# Homelab GitOps repo

Ansible configuration for a home server running Debian.
Everything on the server comes from this repo.

## What you need on your PC

- Ansible (`ansible-core`)
- The collections this repo uses:

  ```bash
  ansible-galaxy collection install -r requirements.yml
  ```

- An SSH key for Ansible:

  ```bash
  ssh-keygen -t ed25519 -C "ansible@homelab" -f ~/.ssh/ansible_homelab
  ```

- The vault password in `~/.config/homelab/vault-pass` (see [Secrets](#secrets)). Keep a copy in your password manager: without it, nobody can decrypt the secrets.

## Setting up a new server

### Step 1: bootstrap

This creates the `ansible` user, installs its SSH key, gives it passwordless sudo, installs `python3-apt` (Ansible's `apt` module needs it, also for `--check`), and copies the vault password to the server.
The `ansible` user doesn't exist yet, so this one run logs in as your existing sudo user with your personal key:

```bash
ansible-playbook bootstrap.yml -e ansible_user=<your-user> -e ansible_ssh_private_key_file=~/.ssh/id_ed25519
```

`-e` overrides the user and key set in the inventory for this run only.

### Step 2: check it worked

```bash
ansible all -m command -a whoami
```

This should print `ansible`.

```bash
ansible all -b -m command -a whoami
```

This should print `root`.

From now on, Ansible connects as `ansible`, and you can run playbooks without any overrides.

### Step 3: apply the configuration

Preview what would change, without changing anything:

```bash
ansible-playbook site.yml --check --diff
```

Apply it:

```bash
ansible-playbook site.yml
```

Run it again: it should finish with `changed=0`. That means the server already matches this repo.

You only need to do this once by hand. The run installs the `gitops` role, and from then on the server applies `main` by itself (see below).

## How changes reach the server

The server runs `ansible-pull` every 15 minutes: it fetches `main` from GitHub and applies `site.yml` to itself. So:

- **Merging a PR to `main` deploys it**, within about 15 minutes.
- **Manual changes on the server are undone** on the next run. Change the repo instead.
- The server only makes outgoing connections. Nothing from the internet needs to reach it.

On the server:

```bash
systemctl list-timers ansible-pull.timer   # when the next run is
journalctl -u ansible-pull -n 50           # output of the last runs
sudo systemctl start ansible-pull          # apply main right now
```

## Secrets

Passwords and tokens live in `group_vars/homelab/vault.yml`, encrypted with `ansible-vault`. The encrypted file is safe in this public repo; the password to decrypt it never is.

- **On your PC**, `ansible.cfg` reads the password from `~/.config/homelab/vault-pass`.
- **On the server**, `ansible-pull` runs as root and reads the same path in root's home. `bootstrap.yml` copies it there.
- **In CI**, a dummy password is enough: lint and syntax-check never decrypt.

```bash
ansible-vault view group_vars/homelab/vault.yml   # read
ansible-vault edit group_vars/homelab/vault.yml   # change or add a secret
```

Name each secret `vault_<name>`, and map it in `group_vars/homelab/vars.yml` to the name roles use (`<name>: "{{ vault_<name> }}"`). That way a search finds where a variable comes from without decrypting anything.

The `vault-encrypted` pre-commit hook and a CI step reject a `vault.yml` that isn't encrypted.

## What gets configured

### `base` role

- Installs the packages listed in `roles/base/defaults/main.yml`
- Turns on automatic security updates with `unattended-upgrades`
- Unmasks and starts the `apt-daily` timers, which some images (such as DietPi) mask by default
- SSH: key-only logins, no root, only `dietpi` and `ansible` from the LAN
- Firewall: `nftables` rules from `roles/base/templates/nftables.conf.j2`
- Blocked IPs: add them to `base_blocked_ips` (`roles/base/defaults/main.yml`) with a reason; they're dropped on every port. To block one right away, before the next run: `sudo nft add element inet host_guard blocked '{ 1.2.3.4 }'`
- Never sleeps: closing the laptop lid does nothing, and suspend and hibernation are masked

Check the timers on the server:

```bash
ansible all -m command -a 'systemctl list-timers apt-daily*'
```

### `gitops` role

- Installs Ansible on the server
- Installs and enables the `ansible-pull` service and timer
- After every run, records the result, duration, changed tasks and applied commit for Prometheus (`/var/lib/prometheus/node-exporter/ansible_pull.prom`)
- Alerts when runs keep failing, stop running, or change something on every run
- **Homelab → GitOps** dashboard: last result, time since the last run and the last success, changed tasks, duration, and the applied commit (links to GitHub)

### `podman` role

- Creates `homelab`, the user every container runs as: rootless, no password, no shell, no sudo, no SSH
- Keeps its systemd running without a login (linger)
- Creates its Quadlet folder `/etc/containers/systemd/users/<uid>/`, owned by root

See its containers on the server:

```bash
sudo systemctl --user -M homelab@ list-units '*.service'
sudo -u homelab podman ps
```

### `traefik` role

- Runs Traefik as a Quadlet on 8080 (redirects to HTTPS) and 8443
- Routes live in `/etc/traefik/dynamic`; each app's role adds its own
- systemd opens 8080/8443 (socket activation), so Traefik sees visitors' real IPs
- Access log: `/var/log/traefik/access.log`, JSON, one line per request, rotated daily (7 days)
- Metrics per router too (`traefik_router_requests_total{router=...}`), so alerts can watch one route, like the Grafana login

### `crowdsec` role

- Bans attackers automatically. The [CrowdSec](https://www.crowdsec.net/) engine (a rootless Quadlet, like the other services) reads Traefik's access log, read-only, and spots password guessing (401s), scanning (404s on `/.env`, `/wp-login.php`…) and known exploit attempts
- The firewall bouncer (Debian package `crowdsec-firewall-bouncer`, on the host: only root can change the firewall) fetches the bans every 10 s and drops those IPs on every port, in its own nftables tables (`crowdsec`, `crowdsec6`), next to `host_guard`
- Bans last 4 hours, then expire on their own. Private IPs (home network, the server itself) and your Tailscale devices are never banned
- Also blocks IPs from CrowdSec's community blocklist (IPs that attacked other CrowdSec users). In return, the engine reports the IPs it bans here (IP, rule, time) to CrowdSec
- The engine's API is on `127.0.0.1:8081`, for the bouncer only. Its key is made on the server the first time (`/etc/crowdsec-engine/bouncer.key`, root only), not in the vault
- `base_blocked_ips` stays for permanent, manual bans
- On the shared network, so Prometheus scrapes its metrics (`crowdsec:6060`). Its API there needs the key too
- **Homelab → CrowdSec** dashboard: IPs banned now, the community blocklist, detections by rule, whether the bouncer enforces the bans, and log lines read
- Alerts (Telegram): `CrowdSecBanned` when it bans someone (which rule; the command to see the IP), `CrowdSecBouncerNotPulling` when bans aren't enforced, `CrowdSecNotReadingLogs` when it lost Traefik's log, `CrowdSecBlocklistStale` when the community blocklist hasn't updated for 6 hours. The engine being down is `TargetDown`

```bash
# Current bans, and why
sudo -u homelab XDG_RUNTIME_DIR=/run/user/$(id -u homelab) podman exec crowdsec cscli decisions list
# Unban an IP (e.g. yours, after mistyping a password too often)
sudo -u homelab XDG_RUNTIME_DIR=/run/user/$(id -u homelab) podman exec crowdsec cscli decisions delete --ip 1.2.3.4
# Ban one by hand for a day
sudo -u homelab XDG_RUNTIME_DIR=/run/user/$(id -u homelab) podman exec crowdsec cscli decisions add --ip 1.2.3.4 --duration 24h
# Is the bouncer working? (last_pull should be seconds ago)
sudo -u homelab XDG_RUNTIME_DIR=/run/user/$(id -u homelab) podman exec crowdsec cscli bouncers list
```

### `prometheus` role

- Installs `prometheus-node-exporter` on the host: CPU, RAM, disk, network and battery
- Runs Prometheus as a Quadlet: scrapes itself, node-exporter and Traefik every 30s, keeps 30 days
- Also scrapes job `dev`: whatever the `dev` user serves on host port 9101 (`prometheus_dev_metrics_port`), its own metrics. Dropped from the network by the firewall; `TargetDown` ignores it
- No port and no route: only Grafana queries it
- Alert rules in `roles/prometheus/files/rules/`: target down, on battery, battery low, CPU, RAM, disk, temperature, Traefik 5xx

### `podman_exporter` role

- Runs [prometheus-podman-exporter](https://github.com/containers/prometheus-podman-exporter) as a Quadlet: CPU, memory, network, disk and state of every container
- Reads them through the `homelab` user's Podman API socket (`podman.socket`, enabled by this role); Prometheus scrapes it every 30s
- Alerts when a container that ran in the last day isn't running, or restarts more than 3 times in an hour
- A container you start by hand as `homelab` (`podman run --rm ...`) counts too: once it exits, `ContainerDown` fires until a day has passed. Silence it in Alertmanager
- **Homelab → Containers** dashboard: a table of every container (state, CPU, memory, uptime) and graphs per container

### `alertmanager` role

- Runs Alertmanager as a Quadlet and sends alerts (and when they resolve) to Telegram
- Bot token from the vault (`vault_telegram_bot_token`); alerts go to your private chat with the bot (`telegram_private_chat_id` in `group_vars/homelab/vars.yml`)
- It runs on the server, so it can't report the server itself being off or offline

### `victorialogs` role

- VictoriaLogs stores the Traefik access log for 30 days; Alloy ships it there
- Every JSON field of a request (IP, path, status, user agent, …) is a searchable field
- Neither has a port or a route: Grafana and Alloy talk to VictoriaLogs on the internal network

### `grafana` role

- Runs Grafana as a Quadlet at `https://<server>:8443/grafana/`; log in as `admin` with the vault password
- `friends` account for friends: read-only (Viewer), password `vault_grafana_viewer_password`, put back on every run if someone changes it
- Data sources (Prometheus, VictoriaLogs) and dashboards come from `roles/grafana/files/provisioning/`
- Plugins in `grafana_plugins` (pinned) are installed at start
- Password attempts are rate-limited in Traefik: 5 at once, then 5 a minute per IP (`grafana_login_burst`, `grafana_login_rate`); over that, `429 Too Many Requests`. Covers the login form (with any trailing `/`, `//` or `%2f`, which Grafana also accepts) and passwords sent with API requests (Basic auth)
- 5 wrong passwords in 5 minutes lock a Grafana user, `admin` included, even for the right password; it unlocks 5 minutes after the guessing stops. While it's locked, `ansible-pull` fails with a message saying so
- Alerts (Telegram) on password guessing: `GrafanaLoginRateLimited` when 10+ attempts were blocked in 15 minutes, `GrafanaLoginFailures` on 20+ wrong passwords in an hour. The **Visitors** dashboard shows which IPs
- Reset the `admin` password on the server (no email reset): `read -rs P`, paste the vault password, then `sudo -u homelab XDG_RUNTIME_DIR=/run/user/<uid> podman exec grafana grafana cli admin reset-admin-password "$P"; unset P`
- **Homelab → Visitors** dashboard: who (IP), where (path), with what (user agent), 404 scanners, every request. **Traffic from** defaults to Internet, hiding your own browsing from the home network
- **Homelab → Host** dashboard: CPU (by mode, per core, load, temperature), RAM (used, cache, free) and disk (space per filesystem, busy time, throughput, IOPS). Colours and dashed lines match the alert thresholds

### `glance` role

- Runs [Glance](https://github.com/glanceapp/glance) as a Quadlet: the home page at `https://<server>:8443/home/`. The bare address `https://<server>:8443/` redirects there
- **Public, no login:** anyone who can reach port 8443 sees it. So it only shows a **status page** (health checks of every service, GitHub and Telegram) and links to the Grafana dashboards; server details, alerts, containers and visitors stay in Grafana, behind its login
- Read-only: root-owned config mounted read-only (`roles/glance/files/glance.yml`), read-only container, and no access to the container socket or the host

### `claude_code` role

Claude Code on the server, driven from the Claude app on your phone or claude.ai/code ([Remote Control](https://code.claude.com/docs/en/remote-control)). The server only connects out, so no port is opened.

- Runs as the `dev` user: no password (unless you set one for [Cockpit](#cockpit-role)), no sudo, no SSH, no access to the containers or the vault (except the two keys below, if you switch them on)
- Works in `/home/dev/src`; clone your repos there
- Installs Claude Code with the native installer (it then updates itself) plus `git`, `gh`, `tmux`, `ripgrep`, `jq`, build tools
- `claude-remote.service` (a `dev` user unit) keeps `claude remote-control` running inside tmux, restarted if it exits
- May serve its own metrics on host port 9101, which Prometheus scrapes as job `dev` (see the `prometheus` role)

One-time login (needs a Claude subscription). On the server, from your own account:

```bash
sudo -iu dev
cd ~/src
claude          # /login, open the link, paste the code; trust the folder; then /exit
gh auth login   # optional: GitHub access for git push and PRs
```

The next `ansible-pull` run (or `sudo systemctl start ansible-pull`) starts Remote Control. Then open the Claude app → Code, and pick the `homelab` session.

```bash
sudo -iu dev tmux attach -t claude                  # watch it (Ctrl-b d to leave)
sudo systemctl --user -M dev@ status claude-remote  # service status
```

Optional keys, in `/home/dev/.secrets` (folder `0700`, files `0600`, owned by `dev`). Switch them on or off in `group_vars/homelab/vars.yml`; switching one off deletes its file.

| Variable | File | What Claude can do with it |
|---|---|---|
| `claude_code_telegram_token` | `telegram-bot-token` | Send you files and messages through the Alertmanager bot (a copy of `vault_telegram_bot_token`). Whoever holds it can also message as the bot and read what is sent to it. |
| `claude_code_grafana_token` | `grafana-token` | Read dashboards, metrics, logs and alert state through Grafana. Token of the `claude` service account, role Viewer (no edits). It lasts 90 days (`claude_code_grafana_token_ttl`); the next run makes a new one when it expires or stops working. |
| `claude_code_gitlab_token` | `gitlab-audit-token` | Push `ui-audit/…` branches and open MRs on GitLab, like the UI audit (a copy of `vault_ui_audit_gitlab_token`). Fine-grained: it can't merge, approve, protect or delete. It also lets this Claude act as the audit bot, so switch it off when it isn't needed. |

To revoke the Grafana token at once, delete the `claude` service account in Grafana → Administration → Service accounts. The next run recreates it only while the switch is on.

### `ui_audit` role

Twice a day, a container with Claude Code, Playwright and `glab` checks the FidoSmartUkma sites for sloppy UI, fixes one kind of problem everywhere it appears and opens a GitLab merge request with before/after screenshots. You review and merge every MR.

- Runs as the `uiaudit` user, separate from `homelab` and `dev`: its own Podman secrets and containers, no password, no shell, no SSH
- The image is built on the server from `roles/ui_audit/files/image/` (Quadlet `.build`); a version change there rebuilds it on the next run of Ansible
- `PROMPT.md` (from `templates/PROMPT.md.j2`) is mounted read-only: changing the prompt is a PR, not a rebuild
- Writes MR descriptions with the `pr-description` skill from `.claude/skills/` (installed to `/config/skills`, linked into the bot's `~/.claude/skills`). The same skill applies to PRs in this repo
- The sites it checks are `ui_audit_sites` in `defaults/main.yml`: repo, branch, how to install, serve and build, and which pages to check. A site must run in the image (Node and Python, no Java, no login)
- Reports each run to Telegram (`ui_audit_telegram_chat_id`; empty turns it off): the bot's short report, and from `ui-audit-failed.service` (`OnFailure=`) a message when a run fails or is stopped at `ui_audit_max_runtime`. Uses the Alertmanager bot's token, as Podman secret `ui-audit-telegram-token`
- At most one open MR per site (branches `ui-audit/…`, label `ui-audit`): a site with one waiting for review is skipped. Notes on what it found, fixed or rejected stay in the `ui-audit-state` volume (`/work/state/notes.md`)
- Tokens from the vault, as Podman secrets: `vault_ui_audit_claude_token` (`claude setup-token`) and `vault_ui_audit_gitlab_token` (fine-grained personal access token for the audited projects: read code and MRs, push branches, open MRs, upload files; no merge, approve, protect or delete)
- `ui-audit.timer` runs it at 06:00 and 19:00 Kyiv time (`ui_audit_schedule`), only when `ui_audit_enabled` is true. Each run stops after `ui_audit_max_runtime`

```bash
sudo systemctl --user -M uiaudit@ start ui-audit       # one run now
sudo journalctl _SYSTEMD_USER_UNIT=ui-audit.service -f       # watch it
sudo journalctl _SYSTEMD_USER_UNIT=ui-audit-build.service  # image build
```

### `tailscale` role

A private network between your own devices ([Tailscale](https://tailscale.com)), to reach the server from anywhere. The server connects out, so no port is opened on the router or in the firewall.

- Installs Tailscale from its own package source, updated automatically like Debian's packages
- The firewall applies to your Tailscale devices too: they reach Traefik (8080 and 8443), but not SSH

One-time login. On the server, from your own account:

```bash
sudo tailscale up --accept-dns=false   # open the link and sign in
```

`--accept-dns=false` keeps the server's own DNS settings. Then open the [machine list](https://login.tailscale.com/admin/machines) and choose **Disable key expiry** for the server, or it drops off the network after 180 days.

### `cockpit` role

[Cockpit](https://cockpit-project.org) at `https://<server>.<your-tailnet>.ts.net`: services, a terminal and scheduled jobs in the browser. **Only devices on your Tailscale network can open it.**

- Listens on `127.0.0.1` only. Tailscale passes visitors on and brings the HTTPS certificate
- You log in as `dev`, which has no sudo: you manage dev's jobs and read their logs. You can look at the system's jobs, but not change them (do that in this repo) or read their logs
- `root`, `dietpi` and `ansible` can't log in (`cockpit_disallowed_users`)

Once, after the [Tailscale login](#tailscale-role):

1. Turn on MagicDNS and HTTPS certificates in the [DNS settings](https://login.tailscale.com/admin/dns). The server's name then appears in public certificate logs, but only your devices can connect to it.
2. Choose a long password for `dev`. Run `openssl passwd -6`, and store the result in the vault as `vault_dev_password_hash` (see [Secrets](#secrets)).

`sudo tailscale serve status` shows the address.

## Repo layout

| File | What it is |
| --- | --- |
| `ansible.cfg` | Ansible settings: inventory path, vault password file, SSH pipelining |
| `inventory/hosts.yml` | The server and how to connect to it from your PC |
| `inventory/local.yml` | The server applying the repo to itself (used by `ansible-pull`) |
| `group_vars/homelab/vault.yml` | Secrets, encrypted (see [Secrets](#secrets)) |
| `group_vars/homelab/vars.yml` | Maps secrets to the names roles use |
| `requirements.yml` | Ansible collections this repo needs |
| `bootstrap.yml` | One-time setup: the `ansible` user and the vault password |
| `site.yml` | Main playbook: applies all roles to the server |
| `roles/base/` | Packages, automatic updates, SSH hardening, firewall |
| `roles/gitops/` | `ansible-pull` timer that applies `main` on the server |
