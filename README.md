# Homarr Dashboard Hub (homarr-sso)

TOS 7 Deb application (iframe / `.sock`): a TOS-authenticated gateway, access-audit portal and
webhook event bridge for Homarr.

## Integration points

- **TOS authentication**: platform `Cookie` + `X-Csrf-Token` headers required (HTTP 401 otherwise).
- **Upstream health probe**: `GET /api/status` probes the configured upstream Homarr
  `/api/health` endpoint (default `http://127.0.0.1:7575`).
- **Webhook bridge**: `POST /v2/proxy/homarr-sso/api/webhook` normalizes Homarr event payloads
  (`type`/`action` or `event` strings; `app`/`board`/`integration`/`user`/`data` blocks):
  - apps / tiles: `app-created`/`app-updated` (low), `app-deleted`/`app-event` (medium), `app-error` (high)
  - boards: `board-created`/`board-updated` (low), `board-event` (medium), `board-deleted` (high)
  - integrations: `integration-created`/`integration-updated` (low), `integration-deleted` (medium)
  - users / auth / system: `user-*`, `login-failed` (high), `login-success` (low),
    `system-down` (high), `system-up` (low)
- **Audit**: `GET /api/audit` records access and normalized webhook events (JSONL, 2 MB rotation).

## Build / test

```bash
python3 gateway-kit/generate.py --app=homarr-sso --name="Homarr Dashboard Hub" \
  --adapter=homarr --upstream=http://127.0.0.1:7575 \
  --repo=https://github.com/yv-meng/homarr-sso --version=1.0.0
python3 test_deb_local.py homarr-sso <work_dir>
```

## Runtime permissions

| Permission / path | Purpose |
|---|---|
| Unix socket `/var/api/homarr-sso.sock` | TOS platform proxy |
| `/usr/local/homarr-sso/data`, `logs` | config + audit logs |
| system user/group `homarr-sso` (created by postinst) | isolated runtime |
| Shared Folder: None | no shared folders used |
