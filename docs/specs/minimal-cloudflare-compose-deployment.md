# Minimal Cloudflare Compose deployment

**Status** In progress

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

- Given both env files are populated, `docker compose config --quiet` succeeds.
- Given a valid token and route to `http://gohigh:4700`, both services start and the public `/api/version` endpoint responds successfully.
- Given the app container is recreated, app data remains in the named Docker volume.
- Given the repo is pushed, it contains deployment, licensing, and spec files only, with no app source or secrets.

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
- [ ] Validate Compose and publish the deployment repository.

## Verification

- [ ] `docker compose config --quiet` succeeds with the local env files.
- [ ] The public homepage and `/api/version` respond successfully after the deployment is reconciled.
- [ ] The published repo contains no secrets or app source.

## Decisions

| Decision | Choice | Reason |
| --- | --- | --- |
| App image | Published GHCR image | The deployment does not build the app. |
| Tunnel origin | `http://gohigh:4700` | Compose service DNS makes the app reachable from `cloudflared`. |
| Project and volume | Keep `gohigh` and `gohigh-data` | Reuses the existing deployment volume. |
