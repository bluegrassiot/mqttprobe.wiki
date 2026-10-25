# Troubleshooting

Common problems and what to do about them.

## Install and first run

**Windows SmartScreen blocks the installer**

Windows SmartScreen may show a blue "Windows protected your PC" screen the first time you run the installer. Click **More info**, then **Run anyway**. This happens because the app is not yet widely downloaded; it does not mean the file is unsafe.

**Linux AppImage fails to start (missing FUSE)**

The AppImage bundles WebKit, GTK, and GStreamer, so the usual cause is a missing FUSE runtime rather than a missing WebKit. Install it with:

```bash
sudo apt install libfuse2
```

On Ubuntu 24.04+, `libfuse2` may not be in the default repos. Enable the universe repository, or use the portable zip instead and install WebKitGTK yourself:

```bash
sudo apt install libwebkit2gtk-4.1-0
```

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

You can have up to 500 subscriptions per connection. Each subscription has its own QoS level; the default is QoS 1.

## Topic exclusions

**Messages are missing even though the subscription looks right**

Check the connection's **Excluded topics** list, on the **On connect** tab of the connection dialog or under the subscription list in the **Subscriptions** tab. An exclusion drops matching messages before they are processed, and adding one also clears data already collected for those topics. See [Connection Setup: Topic exclusions](02-Connection-Setup#topic-exclusions).

**"Invalid topic" when adding a subscription or exclusion**

The filter breaks the MQTT rules: blank, contains a null character, longer than 65,535 UTF-8 bytes, `+` used as part of a level (`temp+`), or `#` used anywhere but as the final whole level (`a/#/b`).

**"Exclude limit (500) reached"**

The connection already has 500 exclusions. Remove one before adding another.

**"Exclusion applied, but clearing existing topic data failed"**

The filter is now active, but MQTTProbe could not delete the stored messages, chart buffers, or Sparkplug topology it already held for those topics. Check the log for the failing component, then remove and re-add the exclusion.

**Sparkplug Nodes view emptied after adding an exclusion**

Excluding a broad Sparkplug filter such as `spBv1.0/#` clears the topology for those topics, so nodes disappear from the view. Use a narrower filter.

**Data did not come back after removing an exclusion**

Removing an exclusion does not restore anything. Messages that arrived while it was active were never stored, and the cleared chart and topology data has to be rebuilt by new traffic. Reconnect if you need the broker to replay retained messages.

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

Port 8080 alone is not enough for LAN access. In OIDC mode the session cookie is marked secure, so browsers only send it over HTTPS, and the OIDC callback itself refuses plain HTTP. Use the production Compose file with Caddy:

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

## Authentication

**Web host: sign in with an identity provider**

Set `Authentication:Mode` to `OIDC` and configure the `Authentication:Oidc` section, then see [OIDC Authentication](09-OIDC-Authentication). In Docker those become environment variables such as `Authentication__Mode=OIDC`. App authentication is available only in the web-based app. Desktop and Android apps do not have app authentication.

**App will not start after enabling OIDC**

The settings are validated at startup and each problem is logged on its own line. Common ones: `Authority is required in OIDC mode.`, `At least one AcceptedValue is required in OIDC mode.`, and `AllowedHosts must be configured (not wildcard) when PublicBaseUrl is not set in OIDC mode.` The full list is in [OIDC Authentication: Fail-fast rules](09-OIDC-Authentication#fail-fast-rules).

**Signed in at the provider, but MQTTProbe shows Access Denied**

The ID token's admission claim does not match `AcceptedValues`. Check the claim name's casing, the value's casing, and any leading slash: Keycloak's group mapper with **Full group path** on emits `/mqttprobe-admins`, while Authentik's `groups` claim emits `mqttprobe-admins`. Also confirm the claim is really in the ID token: MQTTProbe requests only the `openid` and `profile` scopes, so a mapping attached to any other scope never runs.

**Login page says the identity provider is unavailable**

MQTTProbe fetched the provider's discovery document before redirecting you, and could not reach it. Check that `Authority` resolves from the MQTTProbe host or container and that the provider's TLS certificate is trusted there.

**Signed out of MQTTProbe but still signed in at the provider**

The provider's discovery document could not be fetched, or it publishes no `end_session_endpoint`, so MQTTProbe cleared its own cookie and stopped there. The login page says so explicitly. Sign out at the provider directly, or fix discovery.

**Users removed from the allowed group still have access**

The OIDC session cookie has an absolute 8-hour lifetime with no sliding expiration. Removing someone from the group does not cut off an existing session. It ends at the next sign-in, sign-out, or provider back-channel logout.

**Back-channel logout never arrives**

The provider has to reach `/oidc/backchannel-logout` server to server. In Docker, register the in-network address (`http://mqttprobe:8080/oidc/backchannel-logout`) rather than a browser-facing one. Rejections are logged with a reason such as `invalid_signature`, `duplicate_token`, `token_too_old`, or `missing_session_claims`. See [OIDC Authentication: Provider-initiated logout](09-OIDC-Authentication#provider-initiated-logout).

**"Too many login attempts. Please try again later."**

Login POSTs are limited to 5 per minute per client IP. Wait a minute and try again.

## Config and secrets

**"Failed to load config from path; using defaults" (log message)**

The config file (`config/appsettings.json`) is missing, corrupted, or has invalid JSON. MQTTProbe falls back to defaults in memory. If you later save from the UI, the default config can overwrite the file, losing your saved connections and preferences. Fix or restore appsettings.json from a backup before making changes.

**"Failed to load secret store; mutations blocked" (log message)**

The `config/secrets.dat` file is corrupted or was created with a different Data Protection key. Deleting it lets MQTTProbe recreate the store, but you will lose stored broker passwords and certificate envelope material (the AES key and internal PFX password used for client certificates). You will need to re-enter passwords and re-import client certificates.

In Docker, the `mqttprobe-config` volume must keep `secrets.dat` and the `dp-keys/` directory together across restarts. If either is lost, the other becomes useless. See [Docker Deployment](05-Docker-Deployment#volumes) for the volume layout and [Security and Storage](08-Security-and-Storage) for how secrets are stored.

**Desktop: orphaned secret store**

On Windows, macOS, or Linux desktop builds, if encrypted secret files exist but the OS keyring (DPAPI / Keychain / libsecret) is unavailable and no raw `.key` file is present, MQTTProbe cannot decrypt anything. This can happen after a profile migration or OS reinstall. You will need to restore keyring access or accept a full re-setup of connections and certificates.

**Desktop: ambiguous keys**

If the OS keyring and the raw `.key` file both exist but contain different master keys, MQTTProbe will not pick one automatically. Do not casually delete either file. Restore the original OS keyring state (for example, the same user profile on the same OS install) and let MQTTProbe reconcile them on next start.

**Desktop: file fallback is weaker**

When no OS keyring is available, MQTTProbe falls back to a raw file key on disk (`.key`). This protects secrets with AES but relies on filesystem permissions. On Linux the key file is mode 600, but it is still a weaker protection model than OS-managed keys.

## Plugins

**Install rejected: binary packages disabled**

The server returned "Binary plugin packages are disabled on this instance." The `Plugins:AllowBinaryPackages` setting is false. An administrator can re-enable it with the environment variable `Plugins__AllowBinaryPackages=true` or in `appsettings.json` under `Plugins.AllowBinaryPackages`. Protobuf schema packages contain no executable code and are always allowed regardless of this setting. See [Docker Deployment](05-Docker-Deployment#binary-packages) for Docker-specific instructions.

**Package too large, not a zip, or bad content**

Upload failures show specific messages: "Package exceeds the maximum upload size" if the file is too large, "not a readable zip archive" if the file is not a valid zip, or a content validation error if the manifest is missing or invalid (for example, bad package ID or version format). Re-export or re-package the plugin and try again.

**"No writable plugin folder is configured on this host"**

The server has no writable plugin directory. This is common in custom deployments where the `Plugins` mount or path was not configured. In Docker, the `mqttprobe-plugins` volume must be mounted at `/app/Plugins`. See [Docker Deployment](05-Docker-Deployment#volumes).

**Plugin shows Failed or Pending restart**

A plugin listed as **Failed** did not load (for example, a bad DLL or missing dependency). Check the server logs for details. Built-in payload formats still work even when a plugin fails. A plugin showing **Pending restart** needs an app or container restart to take effect. **Pending activation** plugins can apply without a full restart.

In Docker, plugins live in the `mqttprobe-plugins` volume at `/app/Plugins`. Removing or replacing that volume or bind mount loses all uploaded plugins.

**"Plugin loading failed; falling back to built-ins only" (log message)**

The plugin system failed to initialize entirely. MQTTProbe continues with built-in payload formats (JSON, raw hex, Sparkplug B). Check the logs for the underlying exception. This usually means a plugin DLL could not be loaded or a dependency is missing.

See **Settings > Plugins** for the install UI. [Plugins](11-Plugins) covers package layout, activation, and the ChirpStack example.

## Sparkplug B

**Node shows Stale status**

Stale means the node has received data (NDATA or DDATA) but not an NBIRTH. **Request rebirth** is available for any node from the node header, not just stale ones, and publishes an NCMD to `spBv1.0/{groupId}/NCMD/{nodeId}` with the `Node Control/Rebirth` metric set to true. Automatic rebirth is off by default. When enabled in **Settings > Sparkplug**, MQTTProbe requests births for nodes without one and for unresolved sequence gaps, with a configurable cooldown that defaults to 30 seconds. See [Sparkplug Nodes View](12-Sparkplug-Nodes-View) for the controls and settings.

**Malformed protobuf errors in the log**

Messages on `spBv1.0/` topics that are not valid Sparkplug B protobuf will be logged as processing errors. Verify the publisher is sending correctly encoded payloads. See [Message Decoding](03-Message-Decoding) for topic format details.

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
