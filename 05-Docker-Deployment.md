# Docker Deployment

MQTTProbe has an official Docker image on Docker Hub. Use Docker when you want MQTTProbe on a server, for shared team access, or alongside other containers.

## Quick start

```bash
docker compose up -d
```

This starts:

- **MQTTProbe** on `http://localhost:8080`
- **Mosquitto broker** with listeners on ports 1883 (plain), 8883 (TLS), 9001 (WebSocket), and 9002 (secure WebSocket)

The Mosquitto section is included for local evaluation with `allow_anonymous` set to true. Remove or replace it if you already have a broker.

Open `http://localhost:8080` in your browser and complete first-run setup.

## Connect on the same Docker network

When MQTTProbe and your broker are on the same Docker network, MQTTProbe can reach the broker by service name. You do not need to publish the broker port to the host.

1. Both containers need to be on the same user-defined network. The included Compose files already put MQTTProbe and Mosquitto on `mqttprobe-net`.
2. In MQTTProbe, create a connection and set **Host** to the broker's Compose service name (for example `mosquitto`), not `localhost`.
3. Use the broker's internal port (typically `1883` for plain MQTT).

Publishing broker ports to the host (like `1883:1883`) is only needed when clients outside Docker connect to the broker.

For external brokers not in the same Compose stack, use a hostname or IP the container can resolve.

## Access from other machines and TLS

The quick-start Compose file maps port 8080 to the host. That is enough for local testing, but not for other machines on your LAN. MQTTProbe's authentication cookie is secure by default, which means browsers will only send it over HTTPS.

The production Compose file (`docker-compose.prod.yml`) solves this by putting Caddy in front of MQTTProbe:

1. Copy the environment file and set your hostname:

```bash
cp .env.example .env
```

Edit `.env`:

```
MQTTPROBE_HOST=mqtt.example.com
```

2. Start the production stack:

```bash
docker compose -f docker-compose.prod.yml up -d
```

This starts:

- **MQTTProbe** on internal port 8080
- **Caddy** reverse proxy on ports 80 and 443 with automatic TLS
- **Mosquitto** broker with the same four listeners (1883, 8883, 9001, 9002)

Caddy uses a self-signed certificate by default. To trust it on client machines:

```bash
# Export the Caddy root CA
docker compose -f docker-compose.prod.yml cp caddy:/data/caddy/pki/authorities/local/root.crt caddy-root.crt

# Windows: double-click and install to Trusted Root Certification Authorities
# macOS: security add-trusted-cert -d -r trustRoot -k /Library/Keychains/System.keychain caddy-root.crt
# Linux: sudo cp caddy-root.crt /usr/local/share/ca-certificates/ && sudo update-ca-certificates
```

The production Compose file also sets `AllowedHosts` from `MQTTPROBE_HOST` and configures forwarded headers for the Caddy network.

If you use your own reverse proxy instead of Caddy, make sure it terminates TLS, sets `AllowedHosts` to include your hostname, and supports WebSocket upgrade for Blazor Server's SignalR connections.

## Common commands

```bash
# Start services
docker compose up -d

# View logs
docker compose logs -f

# Stop services
docker compose down

# Rebuild after code changes
docker compose up --build -d

# Production start
docker compose -f docker-compose.prod.yml up -d

# Production rebuild
docker compose -f docker-compose.prod.yml up --build -d
```

## Environment variables

These are the variables used by the Compose files.

| Variable | Default | Description |
|----------|---------|-------------|
| `MQTTPROBE_HOST` | `localhost` | Hostname for the Caddy TLS certificate and AllowedHosts |
| `ASPNETCORE_HTTP_PORTS` | `8080` | HTTP listen port (set in the Dockerfile) |

The container also sets `ASPNETCORE_ENVIRONMENT=Production`, enables ICU globalization, and configures forwarded headers for the Caddy network subnet.

## Data persistence

Configuration is stored in a Docker named volume `mqttprobe-config` mounted at `/app/config`:

```
/app/config/
├── appsettings.json    # Connections, auth, preferences, charts, emulators
├── secrets.dat         # Encrypted MQTT broker passwords
└── dp-keys/            # ASP.NET Data Protection keys
```

To back up your configuration:

```bash
docker compose cp mqttprobe:/app/config ./backup
```

## WSL2 and Docker Desktop

If MQTTS connections (port 8883) fail on Docker Desktop for Windows, it is likely a WSL2 MTU issue. The production Compose file sets the network MTU to 1400 to work around this:

```yaml
networks:
  mqttprobe-net:
    driver: bridge
    driver_opts:
      com.docker.network.driver.mtu: 1400
```

The quick-start Compose file does not set this. If you hit the issue there, add the same network config.

## Health check

The container runs a health check against `/health` every 30 seconds (5-second timeout, 10-second start period). You can test it yourself:

```bash
curl http://localhost:8080/health
# OK
```

## Image details

The image is based on `mcr.microsoft.com/dotnet/aspnet:10.0-alpine3.23` (roughly 130 MB). It runs as a non-root user (`appuser`, uid 1000) and uses a multi-stage build.
