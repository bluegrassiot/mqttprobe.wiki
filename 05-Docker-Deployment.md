# Docker Deployment

MQTTProbe has an official Docker image on Docker Hub, published for both `linux/amd64` and `linux/arm64`. Use Docker when you want MQTTProbe on a server, for shared team access, or alongside other containers.

## Compose files

The repository includes three Compose files. Pick the one that fits your situation.

| File | Purpose | Start command |
|------|---------|---------------|
| `docker-compose.yml` | Quick start / local evaluation | `docker compose up -d` |
| `docker-compose.prod.yml` | LAN access with TLS (Caddy) | `docker compose -f docker-compose.prod.yml up -d` |
| `docker-compose.mtls.yml` | mTLS lab testing | `docker compose -f docker-compose.mtls.yml up -d` |

All three include MQTTProbe and a Mosquitto broker on `mqttprobe-net`. The prod file adds Caddy for TLS termination. The mTLS file uses a pre-generated certificate set for client certificate testing.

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

The quick-start Compose file maps port 8080 to the host, which is enough for local testing. Reaching MQTTProbe from another machine takes one more step, and should take two.

### Allow the hostname you browse to

MQTTProbe refuses any `Host` header it was not told to expect, which is what stops DNS-rebinding attacks against the container. Out of the box it only answers to `localhost`, so browsing to the server by IP or hostname returns a **400 "Bad Request - Invalid Hostname"** page. Nothing appears in `docker compose logs`: the rejection is logged at a level the Production config filters out.

Both `docker-compose.yml` and `docker-compose.prod.yml` read the allowed name from `MQTTPROBE_HOST`. Create a `.env` file next to the Compose file:

```
MQTTPROBE_HOST=192.168.1.50
```

Use whatever goes in the address bar — an IP, a LAN hostname such as `mqttprobe.lan`, or a DNS name. Then recreate the container so it picks up the change:

```bash
docker compose up -d --force-recreate mqttprobe
```

Only the host part of the address is checked, so publishing on a different host port (`8095:8080`, say) needs no further change.

### Add TLS

Plain HTTP over the LAN works once the hostname is allowed, but it sends your login credentials and session cookie across the network in the clear. Terminate TLS in front of MQTTProbe for anything beyond a quick look.

The production Compose file (`docker-compose.prod.yml`) does this by putting Caddy in front of MQTTProbe:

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

## Volumes

All three Compose files mount two named volumes for MQTTProbe.

| Volume | Container path | What it holds |
|--------|---------------|---------------|
| `mqttprobe-config` | `/app/config` | `appsettings.json` (connections, auth, preferences, charts, emulators), `secrets.dat` (encrypted MQTT passwords, certificate envelopes), `dp-keys/` (ASP.NET Data Protection keys). See [Security and Storage](08-Security-and-Storage) for encryption details and the `MQTTPROBE_KEK` option. |
| `mqttprobe-plugins` | `/app/Plugins` | Payload format plugin packages (binary DLLs or Protobuf schemas) |

Plugins survive container restarts and image upgrades as long as the volume stays in place. If you switch to a bind mount instead of the named volume, anything uploaded to `/app/Plugins` lives on the host path you bind. Removing or changing that mount loses the uploaded plugins.

### Production-only volumes

The prod Compose file adds two volumes for Caddy:

| Volume | Container path | What it holds |
|--------|---------------|---------------|
| `caddy-data` | `/data` | TLS certificates and keys |
| `caddy-config` | `/config` | Caddy runtime config |

### mTLS lab bind mounts

The mTLS Compose file does not use additional named volumes for Mosquitto. Instead it bind-mounts host paths for the lab certificates and config:

| Host path | Container path | Mode |
|-----------|---------------|------|
| `./deploy/mtls/certs` | `/certs` | read-only |
| `./deploy/mtls/mosquitto.conf` | `/mosquitto/config/mosquitto.conf` | read-only |

These are generated by the cert script (see mTLS lab below). They are not named volumes, so they live directly in your working tree.

### Backing up configuration

Back up the `mqttprobe-config` volume regularly. It contains `appsettings.json`, `secrets.dat`, `dp-keys/`, and certificate blobs. Without `dp-keys/` the encrypted secrets are useless. See [Security and Storage: Backups and recovery](08-Security-and-Storage#backups-and-recovery) for details.

```bash
# Quick start or mTLS
docker compose cp mqttprobe:/app/config ./backup

# Production
docker compose -f docker-compose.prod.yml cp mqttprobe:/app/config ./backup
```

## Plugins

### Binary packages

Binary plugin packages (`.dll` files) are allowed by default. To disable them, set one of:

- Environment variable: `Plugins__AllowBinaryPackages=false`
- In `appsettings.json`: `"Plugins": { "AllowBinaryPackages": false }`

When you install a binary plugin, its code runs inside the application process. Only install plugins you trust.

Protobuf schema packages contain no executable code and remain available even when binary packages are disabled.

## mTLS lab

The mTLS Compose file sets up a Mosquitto broker that requires client certificates on TLS ports. This is for lab testing only. Do not expose it publicly.

1. Generate the certificate set:

```bash
python scripts/dev/generate-mtls-certs.py
```

This creates a CA, server cert, and client cert under `deploy/mtls/certs/`.

2. Start the stack:

```bash
docker compose -f docker-compose.mtls.yml up -d
```

3. In MQTTProbe, import the client certificate:
   - Open **Certificates** and import `deploy/mtls/certs/client.pfx` (password: `changeme`).
   - Create a connection to `127.0.0.1:8883` with **Use TLS** enabled and **Allow untrusted certificate** checked.
   - See [Connection Setup](02-Connection-Setup) for detailed steps on configuring mTLS in the UI.

Ports 1883 and 9001 remain anonymous (no client cert) for comparison testing. Ports 8883 and 9002 require a valid client certificate signed by the lab CA.

## OIDC labs (optional)

The repository includes two optional Compose stacks for testing OIDC authentication locally. These are development and testing labs, not production deployment bundles.

| Lab | Path | What it starts |
|-----|------|---------------|
| Keycloak | `deploy/keycloak/` | Keycloak in dev mode with a pre-imported realm, MQTTProbe, Caddy (local CA), and a CA init step. Identity provider on `keycloak.localhost:8443`, MQTTProbe on `localhost:5001`. |
| Authentik | `deploy/authentik/` | Authentik server and worker, PostgreSQL, MQTTProbe, Caddy (local CA), and a CA init step. Identity provider on `authentik.localhost:9443`, MQTTProbe on `localhost:5001`. |

Both labs configure MQTTProbe for OIDC through environment variables, so there is no `appsettings.json` to edit. Each has its own README with quick-start commands, smoke-test scripts, test credentials, CA trust steps, and cleanup:

- [`deploy/keycloak/README.md`](https://github.com/bluegrassiot/mqttprobe/blob/main/deploy/keycloak/README.md)
- [`deploy/authentik/README.md`](https://github.com/bluegrassiot/mqttprobe/blob/main/deploy/authentik/README.md)

For the full OIDC configuration reference, the provider recipes, and how to point MQTTProbe at a real provider, see [OIDC Authentication](09-OIDC-Authentication).

## Common commands

```bash
# Quick start
docker compose up -d
docker compose logs -f
docker compose down

# Production
docker compose -f docker-compose.prod.yml up -d
docker compose -f docker-compose.prod.yml up --build -d

# mTLS lab
docker compose -f docker-compose.mtls.yml up -d
docker compose -f docker-compose.mtls.yml down
```

## Environment variables

These are the variables used by the Compose files.

| Variable | Default | Description |
|----------|---------|-------------|
| `MQTTPROBE_HOST` | `localhost` | Hostname or IP browsers use to reach MQTTProbe. Sets `AllowedHosts` in both `docker-compose.yml` and `docker-compose.prod.yml`, and the Caddy TLS certificate in the prod file. |
| `ASPNETCORE_HTTP_PORTS` | `8080` | HTTP listen port (set in the Dockerfile) |

The container also sets `ASPNETCORE_ENVIRONMENT=Production`, enables ICU globalization, and configures forwarded headers for the Caddy network subnet.

## WSL2 and Docker Desktop

If MQTTS connections (port 8883) fail on Docker Desktop for Windows, it is likely a WSL2 MTU issue. The production Compose file sets the network MTU to 1400 to work around this:

```yaml
networks:
  mqttprobe-net:
    driver: bridge
    driver_opts:
      com.docker.network.driver.mtu: 1400
```

The quick-start and mTLS Compose files do not set this. If you hit the issue there, add the same network config.

## Health check

The container runs a health check against `/health` every 30 seconds (5-second timeout, 10-second start period). You can test it yourself:

```bash
curl http://localhost:8080/health
# OK
```

## Image details

The image is based on `mcr.microsoft.com/dotnet/aspnet:10.0-alpine3.23` (roughly 130 MB). It runs as a non-root user (`appuser`, uid 1000) and uses a multi-stage build.

The `latest` tag includes both architectures. Docker picks `linux/amd64` or `linux/arm64` automatically, so x86-64 and ARM64 hosts can use the same command. Use a version tag instead of `latest` if you want to stay on a known build.
