# Connection Setup

MQTTProbe connects to one broker at a time. You can save as many connection profiles as you like and switch between them, but only one is active.

## Try without your own broker

On first launch, MQTTProbe seeds three public broker connections so you can explore the app right away:

| Name | Host | Protocol | Port | TLS |
|------|------|----------|------|-----|
| HiveMQ TCP | `broker.hivemq.com` | MQTT | 1883 | No |
| EMQX TLS | `broker.emqx.io` | MQTT | 8883 | Yes |
| Mosquitto WS TLS | `test.mosquitto.org` | WebSocket | 8081 | Yes |

Each one subscribes to `spBv1.0/#` on connect. Client IDs are generated per install, so you will not collide with other MQTTProbe users on these brokers. You can edit or delete these seeds any time.

## Create or edit a connection

1. Open the **Connections** panel.
2. Click **Add Connection** to open the dialog, or pick an existing connection to edit it.
3. Fill in the settings (see tables below).
4. Click **Connect**. If the connection is not saved yet, you will be asked whether to save it.

![The Setup Connection dialog with the HiveMQ seed connection selected, showing the Transport tab](images/connection-setup-transport.png)

## Connection settings

### Identity

| Setting | Description |
|---------|-------------|
| Name | A friendly label for this connection. Required, must be unique among your saved connections. |
| Client ID | The MQTT client ID sent to the broker. Left blank, MQTTProbe generates one (the default pattern is `mqttprobe_` followed by a GUID). |

### Transport

| Setting | Description |
|---------|-------------|
| Protocol | `MQTT` (plain TCP) or `WebSocket` |
| MQTT Version | `3.1.1` (default) or `5.0` |
| Host | Broker hostname or IP address. If MQTTProbe and the broker share a Docker network, use the broker's Compose service name here (for example `mosquitto`). See [Docker Deployment](05-Docker-Deployment). |
| Port | Broker port. A new connection starts at 1883; see common ports below. |
| Username | Optional authentication username. |
| Password | Optional authentication password. Stored encrypted, never in plain text. |
| Connect timeout | Seconds to wait before giving up. Default is 15, valid range is 1 to 120. |

### Common ports

MQTTProbe does not change the port for you when you switch protocol or TLS. A new connection starts with port `1883`; set whatever your broker uses.

These are the ports most brokers use:

| Protocol | Plain | TLS |
|----------|-------|-----|
| MQTT | 1883 | 8883 |
| WebSocket | 8083 | 8084 |

### TLS

| Setting | Description |
|---------|-------------|
| Use TLS | Turns on TLS encryption for the connection. |
| Allow untrusted certificate | Skips certificate validation. Handy for local brokers with self-signed certs, but not something you want in production. |

### WebSocket

| Setting | Description |
|---------|-------------|
| WebSocket base path | Appended to the WebSocket URL. Default is `mqtt`. Some brokers (including the public Mosquitto seed) use an empty path, so clear this field if the broker expects that. |

### On connect

| Setting | Description |
|---------|-------------|
| Subscribe to Sparkplug B topics | When checked, MQTTProbe subscribes to `spBv1.0/#` as soon as the connection opens. |

## Docker same network

If MQTTProbe and the broker run in the same Docker network, set Host to the Compose service name (for example `mosquitto`) and use the broker's internal port. You do not need to publish the broker port to the host for that path. Full details are in [Docker Deployment](05-Docker-Deployment).

## Connection states

| State | What it means |
|-------|---------------|
| Disconnected | Not connected to a broker. |
| Connecting | A connection attempt is in progress. |
| Connected | Active connection to a broker. |
| Failed | The last connection attempt did not succeed. |

## Subscriptions

![The Subscriptions panel with quick-subscribe chips and the active topic filters](images/subscriptions.png)

- Up to 500 subscriptions per connection.
- All subscriptions use QoS 1 (at least once delivery).
- Subscribed topics are saved on the connection profile in `config/appsettings.json`.
- When auto-resubscribe is on (it is by default), MQTTProbe reloads your saved topics after a reconnect.

## Secret storage

Broker passwords are never stored in plain text.

- **Web host:** Encrypted with ASP.NET Data Protection and saved in `config/secrets.dat`.
- **MAUI (mobile/desktop):** Stored in the platform's native secure storage (iOS Keychain, Android Keystore, Windows PasswordVault).
- **Linux/macOS web:** You can set the `MQTTPROBE_KEK` environment variable to provide a custom AES encryption key.

## Validation

Before connecting, MQTTProbe checks that:

- Name is not empty.
- Host is a valid hostname or IP address.
- Port is between 1 and 65535.
- Connect timeout is between 1 and 120 seconds.

If anything is wrong, an error message appears in the connection dialog.
