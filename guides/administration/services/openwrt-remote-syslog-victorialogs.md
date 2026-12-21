---
type: guide
title: OpenWrt remote syslog with VictoriaLogs
description: Collect the syslog of OpenWrt access points in a single lightweight VictoriaLogs container with web UI and HTTP query API.
tags:
- openwrt
- syslog
- victorialogs
- logging
- docker
status: stable
resource: https://docs.victoriametrics.com/victorialogs/
created: 2026-12-20T19:22:39Z
updated: 2026-12-21T10:50:34Z
generated:
  by: claude/opus-5.5
  at: 2026-12-21T10:50:34Z
verified: []
stale_after: 2027-12-20T19:22:39Z
sources:
- id: victorialogs-docs
  resource: https://docs.victoriametrics.com/victorialogs/
- id: victorialogs-syslog-docs
  resource: https://docs.victoriametrics.com/victorialogs/data-ingestion/syslog/
- id: victorialogs-querying-docs
  resource: https://docs.victoriametrics.com/victorialogs/querying/
- id: 2026-12-20-openwrt-remote-syslog-victorialogs
  resource: private:/sources/administration/services/2026-12-20-openwrt-remote-syslog-victorialogs.md
- id: 2026-12-21-victorialogs-basic-auth
  resource: private:/sources/administration/services/2026-12-21-victorialogs-basic-auth.md
relations:
- type: uses
  target: /concepts/network/access-points/openwrt-ap-fleet-policy.md
superseded_by:
---

# OpenWrt remote syslog with VictoriaLogs

OpenWrt keeps its log in a small RAM ring buffer (`logread`), so whatever happened right before a
crash or reboot is gone afterwards. This guide sends the syslog of every OpenWrt AP to one
[VictoriaLogs](https://docs.victoriametrics.com/victorialogs/) container: a single binary with a
built-in syslog receiver, a web UI and an HTTP query API — light enough (tens of MiB RAM) for any
small Docker host, and easy for scripts or AI agents to query.

```mermaid
flowchart LR
    ap1["OpenWrt AP 1"] -- "syslog UDP 514" --> vl["VictoriaLogs container<br/>&lt;log-host&gt;"]
    ap2["OpenWrt AP 2"] -- "syslog UDP 514" --> vl
    apn["OpenWrt AP n"] -- "syslog UDP 514" --> vl
    vl -- "web UI / LogsQL API :9428" --> user["Browser, curl, vlogscli, agent"]
```

## Prerequisites

- A Docker host on the APs' LAN (`<log-host-ip>`), with UDP/TCP 514 and TCP 9428 free.
- SSH access to the OpenWrt APs.
- Alternatives considered: OpenObserve (nicer UI, SQL API, a few hundred MB RAM), Graylog (needs
  MongoDB + OpenSearch — far too heavy for this), Dozzle (Docker container logs only, no syslog).

## Steps

### 1. Run VictoriaLogs

`docker-compose.yaml`:

```yaml
services:
  victorialogs:
    image: victoriametrics/victoria-logs:latest
    container_name: victorialogs
    restart: unless-stopped
    command:
      - "-storageDataPath=/victoria-logs-data"
      - "-retentionPeriod=30d"
      - "-retention.maxDiskSpaceUsageBytes=5GiB"
      - "-syslog.listenAddr.udp=:514"
      - "-syslog.listenAddr.tcp=:514"
      # stamp lines with the receive time (see "Why receive time" below)
      - "-syslog.useLocalTimestamp.udp=true"
      - "-syslog.useLocalTimestamp.tcp=true"
      # stream fields must be a JSON array
      - '-syslog.streamFields.udp=["hostname","app_name"]'
      - '-syslog.streamFields.tcp=["hostname","app_name"]'
    ports:
      - "9428:9428"
      - "514:514/udp"
      - "514:514/tcp"
    volumes:
      - ./data:/victoria-logs-data
```

```bash
docker compose up -d
curl -s localhost:9428/health      # -> OK
```

List all supported flags of the image you pulled with
`docker run --rm victoriametrics/victoria-logs:latest -help | grep syslog`.

### 2. Point each OpenWrt AP at it

```sh
uci set system.@system[0].log_ip='<log-host-ip>'
uci set system.@system[0].log_port='514'
uci set system.@system[0].log_proto='udp'
uci commit system
/etc/init.d/log restart
logger -t syslogsetup "remote syslog enabled"
```

UDP never blocks the AP if the log host is down; use `tcp` if you need delivery guarantees. Only new
lines are forwarded — the existing RAM buffer is not replayed.

### 3. Optional: basic auth for the web UI and API

VictoriaLogs has built-in basic auth, and the password can come from a file, so it never appears in
the compose file. Add to `command:`

```yaml
      - "-httpAuth.username=admin"
      - "-httpAuth.password=file:///run/secrets/httpauth-password"  # wiki:allow
```

and to `volumes:`

```yaml
      - ./secrets/httpauth-password:/run/secrets/httpauth-password:ro  # wiki:allow
```

Create the file before starting the container. A random placeholder locks the UI straight away;
then set the real password interactively, without it landing in the shell history:

```bash
mkdir -p secrets && chmod 700 secrets
(umask 077; openssl rand -base64 24 | tr -d '\n' > secrets/httpauth-password)   # placeholder
docker compose up -d
read -rsp "New password: " p; echo; printf %s "$p" > secrets/httpauth-password; docker restart victorialogs
```

Effect: `/select/vmui/` and the query API answer `401` without (or with a wrong) password;
`/health` stays open, so dashboard status checks keep working; syslog ingestion is not affected.
Scripts and agents can query on the log host itself without ever seeing the password:

```bash
curl -s -u "admin:$(cat secrets/httpauth-password)" localhost:9428/select/logsql/query \
  --data-urlencode 'query=_time:1h | stats by (hostname) count() rows'
```

### 4. Optional: dashboard link

The web UI lives at `http://<log-host-ip>:9428/select/vmui/`. For a
[gethomepage](https://gethomepage.dev) tile, the dashboard-icons name is `victorialogs.svg`
(`victoria-logs.svg` does not exist), and `siteMonitor: http://<log-host-ip>:9428/health` gives an
up/down indicator.

## Verify

```bash
# one row per sending host
curl -s localhost:9428/select/logsql/query \
  --data-urlencode 'query=_time:10m | stats by (hostname) count() rows'
```

Other useful queries:

```text
_time:1h hostname:<ap-hostname>                     # one AP
_time:7d app_name:kernel (ath11k OR "firmware crash")
_time:7d app_name:dropbear "Auth succeeded"         # SSH logins
```

## Troubleshooting

- **Container crash-loops with `cannot parse -syslog.streamFields.udp="hostname": invalid character 'h'
  looking for beginning of value`** — the stream-fields flag takes a JSON array, not a comma list:
  `'-syslog.streamFields.udp=["hostname","app_name"]'` (single quotes around it in YAML).
- **Query returns nothing right after sending a test line** — data becomes searchable after a short
  flush delay (about a second); query again.
- **Every request returns 401 after enabling auth, including from scripts** — pass `-u admin:<password>`;
  only `/health` is exempt. The syslog listener needs no credentials.
- **`hostapd: … nl80211: kernel reports: key addition failed` on every fast roam** — if it is directly
  followed by `AP-STA-CONNECTED <mac> auth_alg=ft`, the roam succeeded; it is log noise, not a fault.
- **A word search for the program name finds nothing** — the program (`logger -t <tag>`, `hostapd`,
  `dropbear`, …) is stored in the `app_name` field; bare words search only the message. Use
  `app_name:<tag>`.
- **Why receive time (`useLocalTimestamp`)?** Many APs have no RTC: after a reboot their first lines
  carry a date months in the past until NTP syncs, and fleets often mix timezones (UTC vs local).
  With the original timestamps those boot lines land at the wrong time, and lines older than
  `-retentionPeriod` are **rejected at ingestion** — exactly the lines you need after a crash.

## Related

- [OpenWrt multi-AP fleet policy](../../../concepts/network/access-points/openwrt-ap-fleet-policy.md) — remote syslog and root access as fleet settings

## Sources

- [VictoriaLogs documentation](https://docs.victoriametrics.com/victorialogs/)
- [VictoriaLogs syslog ingestion](https://docs.victoriametrics.com/victorialogs/data-ingestion/syslog/)
- [VictoriaLogs querying (LogsQL, HTTP API)](https://docs.victoriametrics.com/victorialogs/querying/)
- [Original session notes (private)](../../../../../sources/administration/services/2026-12-20-openwrt-remote-syslog-victorialogs.md)
- [Basic auth session notes (private)](../../../../../sources/administration/services/2026-12-21-victorialogs-basic-auth.md)
