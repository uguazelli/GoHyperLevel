# Deployment repository guidance

This repository contains only the Docker Compose deployment for the published GoHyperLevel image.

## Spec-driven changes

- For changes that affect deployment behavior, write or update a focused spec in `docs/specs/` before implementation.
- Keep specs observable and focused on users, configuration, persistence, security, and recovery behavior.
- Use `docs/specs/feature-template.md` and follow `docs/specs/README.md`.
- Record verification evidence before marking a spec `Verified`.

## Deployment conventions

- Keep the deployment image-only. Do not add a source build context or application source files.
- Keep the `gohigh` Compose project and `gohigh-data` volume names stable unless a spec covers a data migration.
- Keep real `.env` and `.cloudflare.env` files out of Git.
- Validate changes with `docker compose config --quiet` and review the final repository file list for secrets.
