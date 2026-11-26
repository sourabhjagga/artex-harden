# Security notes — this deployment

## Scope
Authorized testing of infrastructure owned by the operator only. No third-party targets.

## Secrets (hard rules)
- Never mount `~/.ssh`, Doppler token, `docker.sock`, or host root into the ARTEX container.
- Never commit API keys, `.env` files, or tokens to this repository.
- LLM keys are entered in the UI and stored encrypted (AES-256-GCM) in PostgreSQL.
- `keys/` (jwt.key, secret.key) must be backed up separately from `data/`.

## Network exposure
- Dashboard: `127.0.0.1:8787` on the host, exposed publicly only via the existing
  Cloudflare Tunnel hostname `artex.managedcloudvps.com` with Cloudflare Access.
- MITM proxy `127.0.0.1:8788` is NEVER exposed publicly.
- UFW is unchanged (22, 80, 443, 443/udp, 41641/udp only).

## Scanning discipline
- `ARTEX_NOISE_PROFILE=quiet` paces platform HTTP calls; raw scanners (nmap, sqlmap,
  ffuf) are NOT paced by it — rely on approval gates and budgets.
- Task budget default 300000 tokens; below 50000 no worker starts.
- Target gate + per-task scope allow-list: only internal IPs for Pass A; only the
  operator's public domains for Pass B on a separate ephemeral runner.
- `hydra`, `john`, `hashcat`, `ncrack` are present in the image (offensive tooling).
  Use only with explicit approval and never against real user credentials/data.

## Known limitation
Prompts and tool outputs are sent to the configured LLM provider. A 100% no-data-out
guarantee would require a local model, which does not fit the host's free RAM well.
The controls above prevent SSH keys / tokens / docker socket from ever reaching ARTEX.
