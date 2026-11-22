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
| Password | Optional authentication password. Stored encrypted, never in plain text. See [Security and Storage](08-Security-and-Storage). |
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

### Client Certificate

MQTTProbe supports mutual TLS (mTLS). The broker verifies your client's identity using a certificate you provide. This section appears only when **Use TLS** is on.

**Formats:**
- PFX/P12 file (optionally password-protected)
- PEM certificate with a separate private key file (optionally password-protected)

If your PFX or key file is password-protected, enter the password in the dialog. The field label is "PFX Password" or "Key Password (if encrypted)" depending on the format. Leave it blank for unencrypted files.

"Allow untrusted certificate" in the TLS section controls *server* certificate validation only and is separate from client certificates.

Imported certificate files are stored as AES-256-GCM encrypted blobs under the app's certificates directory. The encryption key and PFX password live in platform secret storage, not in appsettings.json. On the Web host, the certificate and its password are uploaded to the server. See [Security and Storage](08-Security-and-Storage) for encryption details and what to back up.

### WebSocket

| Setting | Description |
|---------|-------------|
| WebSocket base path | Appended to the WebSocket URL. Default is `mqtt`. Some brokers (including the public Mosquitto seed) use an empty path, so clear this field if the broker expects that. |

### On connect

This tab controls which topic subscriptions are applied automatically when a connection opens.

| Setting | Description |
|---------|-------------|
| Auto-resubscribe on connect | When on, saved on-connect topics are subscribed as soon as the connection opens. Also available as a global toggle in Settings. Default is on. |

Below the toggle is a topic editor where you add the topics this connection should subscribe to on connect. Each entry has a topic filter and a QoS level (default QoS 1). You can add up to 500 topics. There are no hard-coded topic filters; add whatever your broker serves, including Sparkplug wildcards like `spBv1.0/#` if you want them.

Under that editor is an **Excluded topics** panel for this connection's [topic exclusions](02-Connection-Setup#topic-exclusions). Exclusions are not affected by the auto-resubscribe toggle.

When auto-resubscribe is off, the editor is disabled and on-connect subscriptions are not applied. An info message explains that you need to turn auto-resubscribe on before these topics take effect.

If auto-resubscribe is on but the list is empty, no extra subscriptions are added on connect.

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
- Each subscription has its own QoS level. The default is QoS 1 (at least once delivery); you can change it when adding a subscription.
- Subscribed topics are saved on the connection profile in `config/appsettings.json` (see [Security and Storage](08-Security-and-Storage) for where config lives on each platform).
- When auto-resubscribe is on (it is by default), MQTTProbe reloads your saved topics after a reconnect. This is the same toggle shown in the [On connect](#on-connect) tab.

Under the subscription list, the same panel carries an **Excluded topics** editor for the live session. It edits the active connection's [topic exclusions](#topic-exclusions) and saves them to that connection profile.

### Topic exclusions

An exclusion tells MQTTProbe to ignore matching topics. Matching messages are dropped before payload decoding, storage, Sparkplug topology updates, or chart updates. Adding an exclusion also clears data MQTTProbe already holds for those topics.

Use exclusions to quiet noisy broker trees such as `$SYS/#`, or to keep a high-volume telemetry family out of your message list and charts.

Exclusions apply to every subscription that would receive matching messages. They do not change what the broker sends or reduce network traffic: MQTTProbe stays subscribed and discards those messages on arrival. Excluded messages have their own **Messages excluded** counter in the shell bar's metrics panel, separate from **Messages processed** and **Messages dropped**.

#### Where to manage exclusions

The **Excluded topics** panels and the Browser's **Exclude topics** action edit the same list saved with the connection profile:

| Location | Scope |
|----------|-------|
| **Connections** > connection dialog > **On connect** tab | Saved on the connection profile and applied whenever it is active. |
| **Subscriptions** tab | Edits the active connection's list and saves changes straight to its profile. |
| **Browser** > topic selection toolbar > **Exclude topics** | Excludes the selected branches. See [Message Browser](10-Message-Browser#exclude-selected-topics). |

Each **Excluded topics** panel has a count, a topic box, an **Add** button, and a table with multi-select **Remove**. It expands automatically when it contains entries. Exclusions on the **On connect** tab are not affected by **Auto-resubscribe on connect**; they belong to the connection, not the on-connect subscription list.

Save a new connection before adding exclusions. The editor is available to **Admin** and **Operator** roles; other roles can view the list but cannot edit it. Local web sign-ins and admitted OIDC sign-ins are currently granted **Admin**.

Type a filter and press **Add** or Enter. The `$SYS/#` preset chip fills in that filter for you.

#### Filter syntax

Exclusions use the same topic-filter syntax as subscriptions:

| Filter | Matches |
|--------|---------|
| `spBv1.0/GB/Temperature` | That exact topic. |
| `spBv1.0/+/+/cmdstat` | `cmdstat` two levels below `spBv1.0`. |
| `$SYS/#` | Everything under `$SYS`. |
| `spBv1.0/GB/#` | Everything below that group. |
| `#` | Every topic. Use it to silence a connection while you work. |

`+` matches exactly one topic level. `#` matches the level it sits on and everything below it.

#### Limits and validation

| Rule | Detail |
|------|--------|
| Maximum entries | 500 per connection. |
| Maximum length | 65,535 **UTF-8 bytes**, not characters. Multi-byte characters count for more than one byte. |
| Blank entries | Rejected. |
| Null characters | Rejected anywhere in the filter. |
| `#` placement | Only as a whole level, and only as the last level. `a/#/b` is invalid. |
| `+` placement | Only as a whole level. `temp+` is invalid. |
| Duplicates | Rejected. Matching is exact and case-sensitive. |

These same rules apply to subscriptions. You may see these messages:

| Message | Meaning |
|---------|---------|
| `Invalid topic` or `Invalid topic exclusion` | The filter failed syntax or length validation. |
| `Already excluded: <filter>` | That exact filter is already in the list. |
| `Exclude limit (500) reached` or `Topic exclusion limit (500) reached` | The list is full. Remove an entry first. |
| `Failed to save topic exclusions` | The connection profile could not be written, so the change was not applied. |
| `Exclusion applied, but clearing existing topic data failed` | The filter is active, but some stored data could not be removed. |
| `Topic exclusion was removed before its existing data was cleared` | You removed the filter while cleanup was waiting on an in-flight message. |
| `Active connection changed; topic exclusion was not applied` | The active connection changed while the edit was being saved. |

#### Adding an exclusion clears existing data

Adding a filter immediately deletes data MQTTProbe already holds for matching topics:

- Stored messages on those topics.
- Sparkplug B topology entries for those topics.
- Chart buffers for series pointing at those topics, and the discovered-field list for those topics.

Chart definitions are kept. A chart configured for an excluded topic goes flat rather than disappearing, and starts filling again if you remove the exclusion. Because Sparkplug topology is cleared too, a broad filter such as `spBv1.0/#` empties the **Sparkplug Nodes** view. Prefer a narrower filter, such as one family under a node.

An in-flight message that arrived just before you added an exclusion is still processed. Cleanup waits for it to finish, then clears the result, so data handled under the old rules does not remain. If you remove an exclusion while cleanup is waiting, cleanup finishes without clearing data.

Removing an exclusion does not restore anything. Messages that arrived while it was active were never stored; new messages resume processing once it is removed. Chart and topology data must be rebuilt from new traffic. If you need the broker to resend retained messages, reconnect.

#### Sparkplug and emulation

Exclusions filter what MQTTProbe receives. They do not stop emulators from publishing, and traffic published by an MQTTProbe emulator can be excluded like any other traffic. If Sparkplug data is not arriving, check whether its topics are excluded.

#### Persistence

Exclusions are stored per connection profile, alongside its subscriptions, in `config/appsettings.json`. See [Security and Storage](08-Security-and-Storage) for where that file lives on each platform. They survive restarts and are reapplied whenever the connection becomes active. When loading, MQTTProbe keeps the first 500 valid entries and ignores the rest, so a hand-edited file with more than 500 exclusions loads a truncated list.

Switching connections replaces the active exclusion list with that connection's list. Reconnecting reloads the current connection's exclusions.

For related information, see [Message Decoding](03-Message-Decoding), [Security and Storage](08-Security-and-Storage), and [Troubleshooting](06-Troubleshooting).

## Validation

Before connecting, MQTTProbe checks that:

- Name is not empty.
- Host is a valid hostname or IP address.
- Port is between 1 and 65535.
- Connect timeout is between 1 and 120 seconds.

Topic filters used for subscriptions and exclusions are checked against the MQTT rules too: no blank entries, no null characters, at most 65,535 UTF-8 bytes, `+` only as a whole level, and `#` only as a whole final level.

If anything is wrong, an error message appears in the connection dialog.
