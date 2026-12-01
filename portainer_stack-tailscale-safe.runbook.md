# Runbook: Event-Driven Portainer Stack & Tailscale Serve/Funnel Automation

This runbook documents how to automatically expose and tear down Tailscale Serve or Funnel endpoints in real time as containers start and stop in Portainer, using a single event-driven `systemd` service listening to the Docker socket—plus how to manually control a stack from the CLI when needed.

## 1. Prerequisites & Stack Labeling

### 1.1 Install `jq` (for Parsing Docker Event JSON)

```bash
sudo apt update && sudo apt install -y jq
```

### 1.2 Add Tailscale Labels to Your Portainer Stack

Instead of maintaining per-stack scripts or port-polling services, add Docker labels to any service in your Portainer stack's Compose editor. The event listener reads these labels whenever a container starts or stops:

```yaml
services:
  kiwix:
    image: ghcr.io/kiwix/kiwix-serve:latest
    container_name: kiwix
    restart: unless-stopped
    ports:
      - 8085:8080
    volumes:
      - /home/habiwan/kiwix-zim:/data:ro
    command:
      - /data/gutenberg_mul_all_2026-11c.zim
    labels:
      # Required: comma-separated host port(s) to expose via Tailscale
      - tailscale.ports=8085
      # Optional: "serve" (default, tailnet-only) or "funnel" (public internet; ports 443, 8443, 10000 only)
      - tailscale.mode=serve
      # Optional: backend prefix for local HTTPS services (e.g., "https+insecure://127.0.0.1")
      - tailscale.backend_prefix=
```

> **Funnel Port Note:** Tailscale Funnel only supports external `--https` ports `443`, `8443`, or `10000`. Use `tailscale.mode=serve` for tailnet-only access on any port (such as `8085`).

## 2. Event-Driven Docker + Tailscale Listener (`systemd`)

A single `systemd` daemon reconciles running containers on startup and then blocks on `docker events` (zero CPU polling), immediately enabling or disabling only the affected container's Tailscale port rules.

### 2.1 Create the Event Listener Script (`/usr/local/bin/ts-docker-events.sh`)

```bash
#!/usr/bin/env bash
set -euo pipefail

# Tracks active ports per container ID: ACTIVE_CONTAINER_PORTS["<cid>"]="8085,8443"
declare -A ACTIVE_CONTAINER_PORTS=()

log() {
  echo "[ts-docker-events] $*"
}

apply_container() {
  local cid="$1"
  local info
  info=$(docker inspect --format '{{json .Config.Labels}}' "$cid" 2>/dev/null) || return 0

  local ports_csv mode prefix
  ports_csv=$(jq -r '.["tailscale.ports"] // empty' <<<"$info")
  [[ -z "$ports_csv" ]] && return 0

  mode=$(jq -r '.["tailscale.mode"] // "serve"' <<<"$info")
  prefix=$(jq -r '.["tailscale.backend_prefix"] // empty' <<<"$info")

  IFS=',' read -ra ports <<<"$ports_csv"
  for raw_port in "${ports[@]}"; do
    local port="${raw_port// /}"
    [[ -z "$port" ]] && continue

    local target="$port"
    [[ -n "$prefix" ]] && target="${prefix}:${port}"

    log "Enabling Tailscale (${mode}) on https:${port} -> ${target} (container ${cid:0:12})"
    if [[ "$mode" == "funnel" ]]; then
      tailscale funnel --bg --https="${port}" "${target}"
    else
      tailscale serve --bg --https="${port}" "${target}"
    fi
  done

  ACTIVE_CONTAINER_PORTS["$cid"]="$ports_csv"
}

remove_container() {
  local cid="$1"
  local ports_csv="${ACTIVE_CONTAINER_PORTS[$cid]:-}"

  # Fallback if container still exists in Docker metadata (e.g., stopped but not yet removed)
  if [[ -z "$ports_csv" ]]; then
    ports_csv=$(docker inspect --format '{{index .Config.Labels "tailscale.ports"}}' "$cid" 2>/dev/null || true)
  fi
  [[ -z "$ports_csv" || "$ports_csv" == "<no value>" ]] && return 0

  IFS=',' read -ra ports <<<"$ports_csv"
  for raw_port in "${ports[@]}"; do
    local port="${raw_port// /}"
    [[ -z "$port" ]] && continue

    log "Disabling Tailscale rule on https:${port} (container ${cid:0:12})"
    tailscale serve --bg --https="${port}" off || true
  done

  unset 'ACTIVE_CONTAINER_PORTS["$cid"]'
}

reconcile_running() {
  log "Reconciling currently running containers..."
  while IFS= read -r cid; do
    [[ -n "$cid" ]] && apply_container "$cid"
  done < <(docker ps -q)
}

reconcile_running

log "Listening for Docker container events..."
docker events \
  --filter 'type=container' \
  --filter 'event=start' \
  --filter 'event=die' \
  --filter 'event=destroy' \
  --format '{{json .}}' | while IFS= read -r event_json; do
    action=$(jq -r '.Action // empty' <<<"$event_json")
    cid=$(jq -r '.Actor.ID // empty' <<<"$event_json")
    [[ -z "$cid" ]] && continue

    case "$action" in
      start)
        apply_container "$cid"
        ;;
      die|destroy)
        remove_container "$cid"
        ;;
    esac
  done
```

Make the script executable:

```bash
sudo chmod +x /usr/local/bin/ts-docker-events.sh
```

### 2.2 Create and Enable the `systemd` Service (`/etc/systemd/system/ts-docker-events.service`)

```ini
[Unit]
Description=Event-driven Docker to Tailscale Serve/Funnel bridge
After=docker.service tailscaled.service network-online.target
Requires=docker.service tailscaled.service
Wants=network-online.target

[Service]
Type=simple
ExecStart=/usr/local/bin/ts-docker-events.sh
Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target
```

Enable and start the service:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now ts-docker-events.service
```

## 3. Manual CLI Stack Control (Optional Reference)

When you want to stop or start a Portainer stack directly from the Pi 5 CLI with the exact same container removal/recreation behavior as Portainer's **Stop this stack** / **Start this stack** buttons:

1. **Locate the stack's `docker-compose.yml` (avoiding NAS mounts):**
   ```bash
   sudo find /var/lib/docker/volumes/ -name "*.yml" 2>/dev/null | sudo xargs grep -l "<stackname>" 2>/dev/null
   ```
   *(Example output: `/var/lib/docker/volumes/portainer_data/_data/compose/84/docker-compose.yml`)*

2. **Stop & remove stack containers (`Stop this stack` equivalent):**
   ```bash
   sudo docker compose -p <stackname> -f /var/lib/docker/volumes/portainer_data/_data/compose/<stackNR>/docker-compose.yml down
   ```

3. **Create & start stack containers (`Start this stack` equivalent):**
   ```bash
   sudo docker compose -p <stackname> -f /var/lib/docker/volumes/portainer_data/_data/compose/<stackNR>/docker-compose.yml up -d
   ```

*(Because `ts-docker-events.service` listens to Docker socket events, both CLI `up`/`down` and Portainer UI clicks automatically update Tailscale.)*

## 4. Verification Checklist

1. **Confirm the event listener service is running:**
   ```bash
   sudo systemctl status ts-docker-events.service
   ```
   *Expected result:* `active (running)` with startup reconciliation logged.

2. **Start a labeled stack in Portainer (or via `docker compose up -d`):**
   ```bash
   tailscale serve status
   ```
   *Expected result:* The port(s) listed in `tailscale.ports` appear immediately in Tailscale without touching unrelated services.

3. **Stop the stack in Portainer (or via `docker compose down`):**
   ```bash
   tailscale serve status
   ```
   *Expected result:* Only that stack's port rules are turned off while other Tailscale serves/funnels remain intact.
