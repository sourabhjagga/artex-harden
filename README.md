# artex-harden

Pinned deployment of [ARTEX](https://github.com/BaaRai/ARTEX) **v0.7.0** for a
self-hosted Coolify instance. Upstream code and license are preserved verbatim
(AGPL-3.0); see [UPSTREAM-README.md](UPSTREAM-README.md).

## What changed vs upstream
- Image is **built in CI** (GitHub Actions on this public repo — free minutes;
  CircleCI config included as fallback) and pushed to GHCR as
  `ghcr.io/sourabhjagga/artex:v0.7.0`.
- `docker-compose.yml` **pulls** that pinned image instead of building on the host
  (the Coolify host has limited free RAM).
- Dashboard published on `127.0.0.1:8787`; outside access only through the
  existing Cloudflare Tunnel hostname with Cloudflare Access.
- Defaults: `quiet` noise profile, 300k token task budget, internal target allow-list.

## Deploy
1. CI builds and pushes `ghcr.io/sourabhjagga/artex:v0.7.0` (native linux/arm64).
2. In Coolify: **New Resource → Docker Compose → Public Repository** → this repo.
   Add private-registry credential for GHCR and set `POSTGRES_PASSWORD` (simple
   alphanumeric) in the environment.
3. Get the setup token from logs and open `/setup` on `http://localhost:8787`.
4. Configure LLM profiles in **System → LLM**.
5. See [SECURITY-NOTES.md](SECURITY-NOTES.md) before running any task.

## Authorized use only
Test only systems you own or are explicitly authorized in writing to test.
