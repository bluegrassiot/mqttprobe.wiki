# Troubleshooting

Common problems and what to do about them.

## Connection

**"Connection failed. Verify broker, credentials, and transport settings."**

This is the generic connection error. The broker might be down, the host or port might be wrong, or the credentials might not match. If you are using TLS with a self-signed certificate, turn on **Allow untrusted certificate** in the connection settings. For Docker same-network setups, make sure Host is the service name (for example `mosquitto`), not `localhost`. See [Connection Setup](02-Connection-Setup) for the full settings reference.

**Connection drops and reconnects**

MQTTProbe auto-reconnects every 5 seconds. If it recovers on its own, the issue was a brief network blip or broker restart. If it keeps failing, check for NAT or firewall timeouts on the network path and verify the broker keepalive setting.

**WebSocket connection fails**

The default WebSocket base path is `mqtt`. Some brokers (including the public Mosquitto seed) use an empty path, so clear that field if your broker expects it. If you are behind a reverse proxy, it must support WebSocket upgrade for both the app and Blazor Server's SignalR connection.

MQTTProbe connects to one broker at a time. Switch by connecting a different saved profile when you need another broker.

## Subscriptions

**Subscription sync message says the broker may have rejected the topic**

This usually means the broker's ACL is blocking the subscription. Check the broker's ACL configuration and make sure the user has permission for that topic filter. Also verify the topic syntax is valid.

**Subscriptions lost after reconnect**

Auto-resubscribe is a Settings toggle and is on by default. When it is on, MQTTProbe reloads your saved topics from the connection profile after a reconnect. If topics are not coming back, check that toggle.

You can have up to 500 subscriptions per connection. All subscriptions use QoS 1.

## Rate and performance

MQTTProbe has configurable limits in **Settings** (the config keys use camelCase, like `performance.maxMessagesPerSecond`):

| Setting | Default | What it does |
|---------|---------|--------------|
| MaxMessagesPerSecond | 50000 | Drops inbound messages above this rate |
| MaxStoredMessages | 10000 | Rolling buffer of messages kept in memory |
| MaxDisplayMessages | 500 | Messages shown in the message browser |
| MaxTopicNodes | 10000 | Unique topics in the topic tree |

If you see log warnings about the rate limit or topic-tree node limit being reached, use more specific topic subscriptions to reduce traffic. You can also raise these limits in Settings. Changing them in the config file works too, but Settings is the easier path.

## Docker

**Container won't start**

Check the logs:

```bash
docker compose logs mqttprobe
```

**Cannot connect from other machines on the LAN**

Port 8080 alone is not enough for LAN access. MQTTProbe's authentication cookie is secure by default, so browsers only send it over HTTPS. Use the production Compose file with Caddy:

```bash
cp .env.example .env
# Set MQTTPROBE_HOST to your hostname
docker compose -f docker-compose.prod.yml up -d
```

This gives you HTTPS on ports 80 and 443. See [Docker Deployment](05-Docker-Deployment) for details.

**WSL2 MQTTS failures**

If TLS connections on port 8883 fail on Docker Desktop for Windows, it is a known WSL2 MTU issue. The production Compose file sets the network MTU to 1400. If you are using a custom network, add the same MTU setting.

**Health check**

```bash
curl http://localhost:8080/health
# OK
```

Docker uses this endpoint for container health checks. If it fails, check the container logs.

## Config and secrets

**"Failed to load config from path; using defaults" (log message)**

The config file (`config/appsettings.json`) is missing, corrupted, or has invalid JSON. MQTTProbe falls back to defaults in memory. If the bad file is later overwritten by a save, you can lose saved connections and preferences. Fix or restore appsettings.json if you still have a backup.

**"Failed to load secret store; mutations blocked" (log message)**

The `config/secrets.dat` file is corrupted or was created with a different Data Protection key. Deleting it lets MQTTProbe recreate the store, but you will lose stored broker passwords and need to re-enter them. In Docker, make sure the `dp-keys/` directory is preserved in the volume across restarts. The secrets file and the dp-keys directory must stay together.

## Sparkplug B

**Node shows Stale status**

Stale means the node has received data (NDATA or DDATA) but never sent an NBIRTH. A **Request Rebirth** button appears for stale nodes. Clicking it publishes an NCMD to `spBv1.0/{groupId}/NCMD/{nodeId}` with the `Node Control/Rebirth` metric set to true. MQTTProbe also auto-requests rebirth when data arrives for a node that is not Online, with a 30-second cooldown between auto requests.

**Malformed protobuf errors in the log**

Messages on `spBv1.0/` topics that are not valid Sparkplug B protobuf will be logged as processing errors. Verify the publisher is sending correctly encoded payloads. See [Sparkplug B Decode](03-Sparkplug-B-Decode) for topic format details.

## Emulation

**Emulation stops when I did not stop it**

All emulators stop when the main MQTT client disconnects. Reconnect to the broker and start the emulation again. Sparkplug B nodes use their own MQTT session (so the broker can deliver NDEATH via last will), but they still depend on the main connection being active.

**"Error during emulator publish tick" in the logs**

The MQTT connection dropped during a publish cycle, or a metric configuration is invalid. Check that the connection is active and the metric settings make sense.

If the projected message rate goes above roughly 200 per second, MQTTProbe shows a high-throughput warning. See [Emulation](04-Emulation) for rate details.

## Logging

In Docker, view logs with:

```bash
docker compose logs -f
```

To increase verbosity, set environment variables:

```
Logging__LogLevel__Default=Debug
Logging__LogLevel__MqttProbe=Trace
```

## Still stuck

Check [GitHub Issues](https://github.com/bluegrassiot/mqttprobe/issues) for similar problems. If you open a new issue, include the MQTTProbe version, broker type and version, steps to reproduce, and relevant log output.
