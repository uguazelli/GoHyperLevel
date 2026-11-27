# GoHyperLevel Docker Compose deployment

This repository runs the published GoHyperLevel image and a Cloudflare Tunnel connector. It does not need the GoHyperLevel source code or a Dockerfile.

## Configure

Copy both templates:

```sh
cp .env.example .env
cp .cloudflare.env.example .cloudflare.env
```

In `.env`, set `PGHL_BASE_URL` to the public HTTPS URL, `PGHL_DOMAIN` to its hostname, and adjust `PGHL_TIMEZONE` if needed. Keep `PGHL_PROXY_HOPS=2` for this Cloudflare Tunnel setup.

In `.cloudflare.env`, set `TUNNEL_TOKEN` to the token for a remotely managed Cloudflare Tunnel. Keep the filled-in files private. They are ignored by Git.

In Cloudflare Zero Trust, add a published application route for the hostname. Set its service to `http://gohigh:4700`. The `gohigh` service name resolves inside the Compose network.

## Start and check

```sh
docker compose config --quiet
docker compose pull
docker compose up -d
docker compose ps
docker compose logs -f cloudflared
```

The app is also available on the Docker host at `http://127.0.0.1:4700`. After Cloudflare connects, check `https://your-domain.example/api/version`.

On a fresh data volume, open the public URL and complete HyperLevel's one-time setup to create the first account.

## Update and data

Run `docker compose pull && docker compose up -d` to update the published image. App data stays in the `gohigh_gohigh-data` Docker volume across container updates and restarts. `docker compose down` leaves the volume in place. `docker compose down -v` removes it and deletes app data.

See [the deployment spec](docs/specs/minimal-cloudflare-compose-deployment.md) for scope and acceptance criteria.
