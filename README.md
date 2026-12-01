# Event-Driven Portainer Tools in a Stack 
(& Tailscale Serve/Funnel Automation)

---

Docker toolstack for Portainer, now featuring event-driven automation to dynamically expose and tear down Tailscale Serve endpoints when containers start and stop.

## Prerequisites

* **Portainer** installed and running
* **Tailscale** installed and authenticated on the Docker host (with MagicDNS and HTTPS certificates enabled in your tailnet)
* `jq` and `systemd` available on the host OS

## Quick Start (Portainer Stack)

This stack does not require any `.env` configuration.

1. Open your **Portainer** dashboard and navigate to **Stacks** > **Add stack**.
2. Copy the `docker-compose.yml` YAML into the stack web editor.
3. Click **Deploy the stack**.

> **GPU Acceleration Note:** There is a `libretranslate` `-cuda` image variant available if you have an NVIDIA GPU and want better performance. If you are running on **Proxmox**, remember to pass through the GPU to your VM first before deploying the CUDA variant.

---

## Dynamic Tailscale Serve Automation

This repository includes an event-driven `systemd` service and Bash listener that monitors the Docker socket (`/var/run/docker.sock`) in real time. Whenever a container with specific labels starts, stops, or dies, the automation automatically configures or tears down its corresponding `tailscale serve` HTTPS endpoint.

### 1. Container Labels

Add the following labels to any service in your Portainer stack to expose it automatically over your tailnet:

```yaml
labels:
  - "tailscale.serve.enable=true"
  - "tailscale.serve.port=8080"       # Internal container port to proxy
  - "tailscale.serve.path=/"          # Optional: URL path prefix (defaults to /)
  - "tailscale.serve.https=443"       # Optional: Tailnet HTTPS port (defaults to 443)
```

### 2. Host Listener Script (`/usr/local/bin/docker-tailscale-serve.sh`)

Create the event listener script on your Docker host:

```bash
#!/usr/bin/env bash
set -euo pipefail

# Listen for container start, stop, and die events
docker events --filter 'type=container' --filter 'event=start' --filter 'event=stop' --filter 'event=die' --format '{{json .}}' | while read -r event; do
    status=$(echo "$event" | jq -r '.status')
    cid=$(echo "$event" | jq -r '.id')
    cname=$(echo "$event" | jq -r '.Actor.Attributes.name // empty')

    enabled=$(echo "$event" | jq -r '.Actor.Attributes["tailscale.serve.enable"] // "false"')
    [[ "$enabled" != "true" ]] && continue

    target_port=$(echo "$event" | jq -r '.Actor.Attributes["tailscale.serve.port"] // empty')
    serve_path=$(echo "$event" | jq -r '.Actor.Attributes["tailscale.serve.path"] // "/"')
    https_port=$(echo "$event" | jq -r '.Actor.Attributes["tailscale.serve.https"] // "443"')

    [[ -z "$target_port" ]] && continue

    case "$status" in
        start)
            echo "[INFO] Exposing $cname ($cid) on https://$(hostname):${https_port}${serve_path} -> localhost:${target_port}"
            tailscale serve --bg --https="${https_port}" --set-path="${serve_path}" "[http://127.0.0.1](http://127.0.0.1):${target_port}" || true
            ;;
        stop|die)
            echo "[INFO] Tearing down Tailscale Serve for $cname ($cid) on port ${https_port} path${serve_path}"
            tailscale serve --https="${https_port}" --set-path="${serve_path}" off || true
            ;;
    esac
done
```

Make the script executable:

```bash
sudo chmod +x /usr/local/bin/docker-tailscale-serve.sh
```

### 3. Systemd Unit (`/etc/systemd/system/docker-tailscale-serve.service`)

Create a `systemd` service so the listener starts on boot and restarts automatically on failure:

```ini
[Unit]
Description=Event-driven Tailscale Serve automation for Docker containers
After=network-online.target docker.service tailscaled.service
Requires=docker.service tailscaled.service

[Service]
Type=simple
ExecStart=/usr/local/bin/docker-tailscale-serve.sh
Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target
```

Enable and start the service:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now docker-tailscale-serve.service
```

### 4. Verify Status

Check the service logs and active Tailscale Serve routes:

```bash
sudo journalctl -u docker-tailscale-serve.service -f
tailscale serve status
```
