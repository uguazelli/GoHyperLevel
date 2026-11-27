# Minimal Cloudflare Compose deployment

**Status** Verified

## Problem and intended outcome

Running the published GoHyperLevel image through Cloudflare Tunnel does not require the application source tree. This repository should contain only the files needed to run and maintain that deployment.

## Scope

### In scope

- Run the published GoHyperLevel image and `cloudflared` with Docker Compose.
- Keep app data in a named Docker volume.
- Route Cloudflare Tunnel traffic to `http://gohigh:4700` over the Compose network.
- Document configuration, updates, and data persistence.

### Out of scope

- Building the app from source or changing application behavior.
- Optional Caddy, Nango, OpenShorts, or other services.
- Changing or deleting the existing app data volume.

## Requirements

- Use the prebuilt GHCR image with no build context.
- Keep the app reachable on the Compose network and bind its optional host port to loopback.
- Read the Cloudflare tunnel token from `.cloudflare.env`.
- Ignore populated environment files and provide sanitized examples.
- Preserve the `gohigh` project and `gohigh-data` volume names.

## Acceptance criteria

- Given `.env.example` and `.cloudflare.env.example` are copied to their expected names, `docker compose config --quiet` succeeds.
- Compose defines only the app and `cloudflared`, uses the published app image without a build context, waits for the app health check, and routes through the service name `gohigh`.
- The app port is bound to host loopback and the named data volume uses the existing `gohigh` project and `gohigh-data` volume names.
- The GitHub repository contains the deployment, licensing, and spec files only. Populated `.env` and `.cloudflare.env` files are absent.

## Failure and recovery

- Missing env files are explained by the setup instructions.
- Invalid tokens or route origins can be diagnosed with `docker compose logs cloudflared` and the documented origin URL.
- Container removal preserves the named volume. Volume removal deletes app data.

## Constraints

- Do not publish the app port on a public host interface.
- Keep runtime credentials out of Git.
- Preserve upstream attribution for adapted deployment configuration.

## Implementation slices

- [x] Add a minimal image-only Compose setup and safe env examples.
- [x] Document Cloudflare route setup, startup, updates, and persistent data.
- [x] Add spec workflow files.
- [x] Validate Compose and publish the deployment repository.

## Verification

- [x] `docker compose config --quiet` passed in a temporary copy using both example env files.
- [x] The staged repository contained 11 deployment, licensing, and spec files, with no app source or populated env files.
- [x] GitHub returned the pushed README, Compose file, and spec. Requests for `.env` and `.cloudflare.env` returned 404.

## Decisions

| Decision | Choice | Reason |
| --- | --- | --- |
| App image | Published GHCR image | The deployment does not build the app. |
| Tunnel origin | `http://gohigh:4700` | Compose service DNS makes the app reachable from `cloudflared`. |
| Project and volume | Keep `gohigh` and `gohigh-data` | Reuses the existing deployment volume. |
