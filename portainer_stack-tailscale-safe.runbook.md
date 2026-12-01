# Runbook: Portainer Stack & Tailscale Serve/Funnel Automation

This runbook documents how to locate a Portainer-managed stack on disk, inspect its host ports, and create both a manual per-stack control script (`start` / `stop`) and an automatic `systemd` port watcher that keeps per-port Tailscale Serve or Funnel rules in sync when stacks are started or stopped via the Portainer UI.

## 1. Prerequisites & Discovery

### 1.1 Find the Stack's `docker-compose.yml`

Search only inside `/var/lib/docker/volumes/` so `find` does not traverse slow or large NAS mounts:

```bash
sudo find /var/lib/docker/volumes/ -name "*.yml" 2>/dev/null | sudo xargs grep -l "<stackname>" 2>/dev/null
```

* **Expected output path format:**
  `/var/lib/docker/volumes/portainer_data/_data/compose/<stackNR>/docker-compose.yml`

### 1.2 Identify the Host Ports Used by the Stack

Inspect the `ports:` mappings in the located `docker-compose.yml` file (or check the running stack in Portainer):

```bash
sudo cat /var/lib/docker/volumes/portainer_data/_data/compose/<stackNR>/docker-compose.yml
```

* Note every **host port** on the left side of `<HOST_PORT>:<CONTAINER_PORT>` (for example, `8085` in `8085:8080`, or `9443` in `9443:9443`).
* Note whether the local container port expects **HTTP** (standard port target like `8085`) or **HTTPS** with a self-signed certificate (requires `https+insecure://127.0.0.1:9443`).

### 1.3 Verify Tailscale CLI Access

Ensure `tailscale serve` / `tailscale funnel` works on your Raspberry Pi 5 (with `sudo` if required):

```bash
tailscale serve status
```

## 2. Per-Stack Control Script (`stack-ctl.sh`)

Create a dedicated script for each stack (for example, `~/scripts/kiwix-ctl.sh`) using the template below, fill in the `TODO` configuration block, and make it executable (`chmod +x ~/scripts/kiwix-ctl.sh`).

### How `start` Works

1. Checks each configured host port to see if anything is currently bound to it.
2. If **Tailscale** (`tailscaled`) is holding the port, clears that specific port rule via `tailscale serve --bg --https=<PORT> off`. If a **non-Tailscale** process is holding the port, prints the conflicting process and exits with an error before starting containers.
3. Starts the stack via `sudo docker compose -p <stackname> -f <compose_path> up -d`.
4. Publishes each configured port via `tailscale serve` or `tailscale funnel` (using `https+insecure://127.0.0.1:<PORT>` when configured for local HTTPS backends).

### How `stop` Works

1. Tears down and removes the stack's containers and networks via `sudo docker compose -p <stackname> -f <compose_path> down` (matching Portainer's **Stop this stack** button).
2. Disables **only** this stack's ports in Tailscale using one `tailscale serve --bg --https=<PORT> off` command per port so all other Tailscale serves and funnels remain untouched.

### Script Template

```bash
#!/usr/bin/env bash
set -euo pipefail

# ==============================================================================
# TODO: Configure these variables for your specific Portainer stack
# ==============================================================================
STACK_NAME="kiwix"
COMPOSE_FILE="/var/lib/docker/volumes/portainer_data/_data/compose/84/docker-compose.yml"

# TODO: List every host port used by this stack (space-separated)
PORTS=(8085)

# TODO: Choose "serve" (tailnet-only) or "funnel" (public internet)
TAILSCALE_MODE="serve"

# TODO: Leave empty ("") for standard HTTP backends (passes <PORT> directly).
# Set to "https+insecure://127.0.0.1" for local HTTPS backends (e.g., Portainer 9443).
BACKEND_PREFIX=""
# ==============================================================================

port_in_use() {
  local port="$1"
  sudo ss -H -tulpn "sport = :${port}" 2>/dev/null | grep -q .
}

port_used_by_tailscale() {
  local port="$1"
  sudo ss -H -tulpn "sport = :${port}" 2>/dev/null | grep -qi "tailscaled"
}

start_stack() {
  echo "[1/4] Checking port availability for stack '${STACK_NAME}'..."
  for port in "${PORTS[@]}"; do
    if port_in_use "$port"; then
      if port_used_by_tailscale "$port"; then
        echo "[2/4] Port ${port} is currently held by Tailscale. Clearing stale rule..."
        sudo tailscale serve --bg --https="${port}" off
      else
        echo "ERROR: Port ${port} is already in use by another process. Aborting." >&2
        sudo ss -tulpn "sport = :${port}" >&2 || true
        exit 1
      fi
    fi
  done

  echo "[3/4] Starting Docker Compose stack '${STACK_NAME}'..."
  sudo docker compose -p "${STACK_NAME}" -f "${COMPOSE_FILE}" up -d

  echo "[4/4] Configuring Tailscale (${TAILSCALE_MODE}) for stack ports..."
  for port in "${PORTS[@]}"; do
    local target
    if [[ -n "$BACKEND_PREFIX" ]]; then
      target="${BACKEND_PREFIX}:${port}"
    else
      target="${port}"
    fi

    if [[ "$TAILSCALE_MODE" == "funnel" ]]; then
      sudo tailscale funnel --bg --https="${port}" "${target}"
    else
      sudo tailscale serve --bg --https="${port}" "${target}"
    fi
  done

  echo "Done. Stack '${STACK_NAME}' is up."
}

stop_stack() {
  echo "[1/2] Stopping and removing containers for stack '${STACK_NAME}'..."
  sudo docker compose -p "${STACK_NAME}" -f "${COMPOSE_FILE}" down

  echo "[2/2] Removing Tailscale rules for stack ports only..."
  for port in "${PORTS[@]}"; do
    sudo tailscale serve --bg --https="${port}" off || true
  done

  echo "Done. Stack '${STACK_NAME}' is stopped."
}

case "${1:-}" in
  start)
    start_stack
    ;;
  stop)
    stop_stack
    ;;
  *)
    echo "Usage: $0 {start|stop}" >&2
    exit 2
    ;;
esac
```

## 3. CLI Verification Checklist

### Verify `start`

```bash
./kiwix-ctl.sh start
sudo docker ps --filter "label=com.docker.compose.project=kiwix"
tailscale serve status
```

* **Expected result:** Stack containers are `Up`, and `tailscale serve status` lists the HTTPS endpoints for your stack's configured ports.

### Verify `stop`

```bash
./kiwix-ctl.sh stop
sudo docker ps -a --filter "label=com.docker.compose.project=kiwix"
tailscale serve status
```

* **Expected result:** `docker ps -a` returns no containers for the stack (matching Portainer's **Stop this stack** state), and `tailscale serve status` shows your stack's ports removed while any other Tailscale serves/funnels remain active.

## 4. Automatic Port Watcher via `systemd` (Tailscale Only)

Create one dedicated `systemd` service per stack (**TODO:** manually create one `systemd` service per stack, tailoring `serve` vs. `funnel` and the port list). This service polls the stack's host port(s) and runs **only** `tailscale` commands—one command per port—so starting or stopping the stack in the Portainer UI automatically enables or disables only this stack's Tailscale rules without touching other stacks or funnels.

> **Funnel Port Note:** Tailscale Funnel only supports external `--https` ports `443`, `8443`, or `10000`. Use `TS_CMD="serve"` for tailnet-only access on any port (such as `8085`), or `TS_CMD="funnel"` when exposing on an allowed Funnel port.

### 4.1 Create the Watcher Script (`/usr/local/bin/ts-stack-watch-<stackname>.sh`)

Edit the `TODO` lines at the top of the script for each stack:

```bash
#!/usr/bin/env bash
set -euo pipefail

# ==============================================================================
# TODO: Configure these variables for your specific stack's systemd watcher
# ==============================================================================
# TODO: Set one or more host ports used by this stack (space-separated)
PORTS=(8085)

# TODO: Choose "serve" (tailnet-only) or "funnel" (public internet; requires allowed --https port)
TS_CMD="serve"

# TODO: Optional HTTPS backend prefix per port, e.g. "https+insecure://127.0.0.1" or leave "" for plain port
BACKEND_PREFIX=""

POLL_INTERVAL=5
# ==============================================================================

declare -A ACTIVE_PORTS=()

port_listening() {
  local port="$1"
  ss -H -tln "sport = :${port}" 2>/dev/null | grep -q .
}

enable_port() {
  local port="$1"
  local target
  if [[ -n "$BACKEND_PREFIX" ]]; then
    target="${BACKEND_PREFIX}:${port}"
  else
    target="${port}"
  fi

  # One tailscale command per port
  if [[ "$TS_CMD" == "funnel" ]]; then
    tailscale funnel --bg --https="${port}" "${target}"
  else
    tailscale serve --bg --https="${port}" "${target}"
  fi
  ACTIVE_PORTS["$port"]=1
}

disable_port() {
  local port="$1"
  # One tailscale command per port (leaves other ports/services untouched)
  tailscale serve --bg --https="${port}" off || true
  unset 'ACTIVE_PORTS["$port"]'
}

cleanup() {
  for port in "${!ACTIVE_PORTS[@]}"; do
    disable_port "$port"
  done
  exit 0
}
trap cleanup SIGTERM SIGINT

for port in "${PORTS[@]}"; do
  ACTIVE_PORTS["$port"]=0
done

while true; do
  for port in "${PORTS[@]}"; do
    if port_listening "$port"; then
      if [[ "${ACTIVE_PORTS[$port]:-0}" -eq 0 ]]; then
        enable_port "$port"
      fi
    else
      if [[ "${ACTIVE_PORTS[$port]:-0}" -eq 1 ]]; then
        disable_port "$port"
      fi
    fi
  done
  sleep "$POLL_INTERVAL"
done
```

Make the script executable:

```bash
sudo chmod +x /usr/local/bin/ts-stack-watch-<stackname>.sh
```

### 4.2 Create and Enable the `systemd` Service (`/etc/systemd/system/ts-stack-watch-<stackname>.service`)

Create one unit file per stack (replace `<stackname>` and adjust `ExecStopPost` port(s)):

```ini
[Unit]
Description=Tailscale port watcher for stack <stackname>
After=network-online.target tailscaled.service
Wants=network-online.target
Requires=tailscaled.service

[Service]
Type=simple
ExecStart=/usr/local/bin/ts-stack-watch-<stackname>.sh
# TODO: Add one ExecStopPost line per port used by this stack
ExecStopPost=/usr/bin/tailscale serve --bg --https=8085 off
Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target
```

Enable and start the service:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now ts-stack-watch-<stackname>.service
```

### 4.3 `systemd` Watcher Verification

1. **Confirm the watcher is running:**
   ```bash
   sudo systemctl status ts-stack-watch-<stackname>.service
   ```
   *Expected result:* Status shows `active (running)` with no errors.
2. **Test starting via Portainer UI:** Start the stack in Portainer and check `tailscale serve status` (or `tailscale funnel status`).
   *Expected result:* The configured port(s) appear in Tailscale output within a few seconds while unrelated serves/funnels remain unchanged.
3. **Test stopping via Portainer UI:** Stop the stack in Portainer and check `tailscale serve status`.
   *Expected result:* Only this stack's port rule(s) are turned off while other Tailscale rules stay active.
