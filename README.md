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

A systemd timer pulls this repository and redeploys the stack daily at 06:00 (server local time). The units live in `systemd/` and are linked, not copied, so editing them in the repository takes effect after a reload:

    sudo systemctl link ~/tailscale/systemd/tailscale-update.service ~/tailscale/systemd/tailscale-update.timer
    sudo systemctl enable --now tailscale-update.timer

After changing a unit file: `sudo systemctl daemon-reload`.

Run it now: `sudo systemctl start tailscale-update.service`. Logs: `journalctl -u tailscale-update`. Next run: `systemctl list-timers tailscale-update`.

The service pulls as the repository owner and runs `docker compose` as root. Whatever lands on `main` is deployed the next morning, so keep push access tight.

