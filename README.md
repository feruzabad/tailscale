# tailscale

Tailscale as a Docker Compose stack: the host joins the tailnet (host network, kernel mode). Server-specific names live in `.env`, not in the repo.

## Install

    git clone https://github.com/feruzabad/tailscale.git ~/tailscale
    cd ~/tailscale
    cp env.example .env && chmod 600 .env && $EDITOR .env
    sudo docker compose up -d

`TS_AUTHKEY` is only needed the first time. Once the state volume holds the node's identity, it can stay empty. Use a reusable, non-ephemeral key.

## Update

    cd ~/tailscale && git pull && sudo docker compose up -d

Renovate bumps the image tag (and digest) in `compose.yaml`.

## Automatic updates

A systemd timer pulls this repository and redeploys the stack daily at 06:00 (server local time). The units are templates in `systemd/`; the instance name is the user that owns the checkout in `~/tailscale`. They are linked, not copied, so editing them in the repository takes effect after a reload. Replace `USER` with that user:

    sudo systemctl link ~USER/tailscale/systemd/tailscale-update@.service ~USER/tailscale/systemd/tailscale-update@.timer
    sudo systemctl enable --now tailscale-update@USER.timer

After changing a unit file: `sudo systemctl daemon-reload`.

Run it now: `sudo systemctl start tailscale-update@USER.service`. Logs: `journalctl -u tailscale-update@USER`. Next run: `systemctl list-timers 'tailscale-update@*'`.

The service pulls as `USER` and runs `docker compose` as root. Whatever lands on `main` is deployed the next morning, so keep push access tight. Requirements: systemd 239 or newer, `git` and `docker` on the default service `PATH`, and the checkout in `~/tailscale`.
