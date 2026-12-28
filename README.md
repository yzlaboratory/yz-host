# yz-host

Shared, parameterized host hardening and bootstrap script for the
`yzlaboratory` VPS hosts (`yz-infra` app host, `yz-observability`, …).

Consumed as a **vendored file pinned by version + sha256** — no git
submodules.

## Files

- `harden.sh` — idempotent host hardening run by cloud-init (or manually):
  base packages, Docker Engine with json-file log rotation, deploy user,
  SSH/sudoers, Tailscale install + join, UFW, fail2ban fallback, unattended
  upgrades, swap, sysctl, journald limits, directory creation.
- `harden.sh.sha256` — checksum consumed by consumer vendor scripts.
- `vendor-harden.sh` — reference copy of the consumer-side vendor script.

## Role configuration

Cloud-init writes `/etc/<stack>/bootstrap.env` and embeds `harden.sh`.
`STACK_NAME` selects defaults; `bootstrap.env` may override:

| Variable | Default (`yz-infra`) | Default (`yz-observability`) |
|---|---|---|
| `CONFIG_DIR` | `/etc/<stack>` | `/etc/<stack>` |
| `LOG_FILE` | `/var/log/<stack>-harden.log` | `/var/log/<stack>-harden.log` |
| `UFW_PUBLIC_PORTS` | `80 443` | *(empty)* |
| `TAILNET_EXTRA_PORTS` | *(empty; SSH port always allowed on tailscale0)* | `443 3000 3100 3200 9009 4318` |
| `DEPLOY_DIRS` | `/srv/apps /srv/proxy /srv/ops` | `/srv/observability /srv/observability-ops` |
| `ROOT_DIRS` | *(empty)* | `/var/lib/observability` |
| `UID_DIRS` (`uid:gid:path`) | *(empty)* | grafana 472, loki/tempo/mimir 10001 dirs |

Common variables come from `bootstrap.env`: `DEPLOY_USER`,
`DEPLOY_SSH_PUBLIC_KEY`, `ENABLE_TAILSCALE`, `TAILSCALE_AUTH_KEY`,
`TAILSCALE_HOSTNAME`, `TAILSCALE_SSH`, `ALLOW_TAILSCALE_UDP`, `SSH_PORT`,
`SWAP_SIZE_MB`, `TIMEZONE`.

## Consuming in a repo

Each consumer repo has:

```
host/harden.version        # e.g. v1.0.0
host/harden.sh             # vendored, never hand-edited
scripts/vendor-harden.sh   # sync / --check / --update
```

- `scripts/vendor-harden.sh` downloads `harden.sh` + `harden.sh.sha256` at the
  pinned tag, verifies the checksum, and writes `host/harden.sh`.
- `scripts/vendor-harden.sh --check` fails CI if the committed file drifted.
- `scripts/vendor-harden.sh --update v1.1.0` bumps the pin and vendors it.

The provision workflows also run `--check` before `tofu plan`, since cloud-init
embeds the vendored file at plan time.

## Releasing a change

1. Edit `harden.sh`, update `harden.sh.sha256`:
   `shasum -a 256 harden.sh > harden.sh.sha256`.
2. Commit, then tag `vX.Y.Z` and push the tag.
3. In each consumer: `scripts/vendor-harden.sh --update vX.Y.Z`, review diff,
   commit.
4. Existing hosts are not updated automatically (cloud-init is one-shot);
   re-run the script over SSH or rebuild the host.

## Local checks

```sh
shellcheck -S warning harden.sh vendor-harden.sh
shasum -a 256 -c harden.sh.sha256
```
