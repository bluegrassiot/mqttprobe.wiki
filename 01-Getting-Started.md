# Getting Started

MQTTProbe is an MQTT monitoring and testing tool. You can browse live topics, inspect payloads, subscribe and publish, and decode or emulate Sparkplug B traffic.

## Platform support

| Platform | How it runs |
|----------|-------------|
| Windows desktop | MAUI app from Releases |
| macOS | MAUI app from Releases |
| Linux desktop | Photino app from Releases |
| Android | MAUI APK from Releases (sideload) |
| iOS | Not available yet (App Store release pending; no sideload) |
| Docker | Compose files and Docker Hub image |
| Web (self-hosted) | Prebuilt Blazor binaries on [Releases](https://github.com/bluegrassiot/mqttprobe/releases) |

## Desktop and mobile layouts

MQTTProbe adapts to your screen size. On desktop-sized windows, the panels (Browser, Nodes, Charts, Subscriptions, Publish, Emulation, Settings) appear as tabs across the top. On phones and narrow windows, navigation moves to a bar at the bottom of the screen, and panels like the topic tree collapse behind buttons. The screenshots in this wiki mostly show the desktop layout, but the same features are available on both.

<img src="images/mobile-browser.png" width="320" alt="MQTTProbe on a phone-sized screen, with navigation in a bottom bar">

## Quick start: download (recommended)

For most people, the quickest path is to grab a release and run it. You do not need the .NET SDK or Docker for desktop and Android builds.

1. Open the latest release: [github.com/bluegrassiot/mqttprobe/releases](https://github.com/bluegrassiot/mqttprobe/releases)
2. Download the file for your platform:

| Platform | Artifact | Notes |
|----------|----------|-------|
| Windows | `mqttprobe-windows-*.zip` | Extract and run. The build is unsigned, so SmartScreen may warn you. Use More info, then Run anyway if you trust the download. |
| macOS | `mqttprobe-macos-*.zip` | Extract and run. Signed and notarized. |
| Linux desktop | `mqttprobe-desktop-linux-x64-*.zip` | Install WebKitGTK, then run (commands below). |
| Android | `mqttprobe-android-*.apk` | Install on the device (Android 7.0+). Allow unknown apps if the system asks. |

Linux desktop:

```bash
sudo apt install libwebkit2gtk-4.1-0   # Debian/Ubuntu
# extract the zip, then:
chmod +x MqttProbe.Desktop && ./MqttProbe.Desktop
```

When the app starts, finish first-run setup, then connect to a broker.

## Quick start: Docker

Use Docker if you want MQTTProbe on a server, for shared team access, or next to other containers.

```bash
git clone https://github.com/bluegrassiot/mqttprobe.git
cd mqttprobe
docker compose up -d
```

Open http://localhost:8080 in your browser.

If MQTTProbe and the broker are on the same Docker network, set Host to the broker service name (for example `mosquitto`). You do not need to publish the broker port on the host for that path. See [Docker Deployment](05-Docker-Deployment) for TLS, LAN access, reverse proxies, and production Compose.

## First-run setup

1. Launch MQTTProbe (desktop, Android, Docker, or web).
2. On first launch you go to `/Setup`.
3. Create an admin username and password.
4. Open **Connections**, add a broker, and connect.

![The Setup Connection dialog shown when MQTTProbe is not connected to a broker](images/setup-connection-dialog.png)

For TLS, WebSocket, subscriptions, and secrets, continue with [Connection Setup](02-Connection-Setup).

## Configuration

Settings live in `config/appsettings.json`. Broker passwords are stored encrypted, not in plain text.

On Linux and macOS, the config file is owner-only (mode 600) when that applies.

In Docker, config is kept in a named volume across restarts. Details are in [Docker Deployment](05-Docker-Deployment).

## Building from source

If you are developing MQTTProbe (web host from source, MAUI workloads, tests), use the [repository README](https://github.com/bluegrassiot/mqttprobe).
