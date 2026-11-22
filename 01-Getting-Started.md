# Getting Started

MQTTProbe is an MQTT monitoring and testing tool. You can browse live topics, inspect payloads, subscribe and publish, and decode or emulate Sparkplug B traffic.

## Platform support

| Platform | How it runs |
|----------|-------------|
| Windows desktop | Installer / portable from Releases (in-app updates on installer) |
| macOS | App Store, or installer `.pkg` / portable from Releases (signed and notarized, in-app updates on installer) |
| iPhone / iPad | App Store |
| Linux desktop | AppImage / portable from Releases (in-app updates on AppImage install) |
| Android | APK from Releases (sideload) |
| Docker | Compose + Docker Hub image `bluegrassiot/mqttprobe` for `linux/amd64` and `linux/arm64` |
| Web (self-hosted) | Prebuilt web binaries on Releases |

## Quick start: download (recommended)

For most people, the quickest path is to grab a release and run it. You do not need the .NET SDK or Docker for desktop and Android builds.

| Platform | Recommended artifact | Notes |
|----------|----------------------|-------|
| Windows | [MQTTProbe-win-Setup.exe](https://github.com/bluegrassiot/mqttprobe/releases/latest/download/MQTTProbe-win-Setup.exe) | Per-user, auto-update. SmartScreen may warn you: use More info, then Run anyway. |
| macOS | [App Store](https://apps.apple.com/us/app/mqttprobe-mqtt-client/id6822484688) | macOS 14+. The standalone [`.pkg`](https://github.com/bluegrassiot/mqttprobe/releases/latest/download/MQTTProbe-osx-Setup.pkg) is still on Releases: signed and notarized, auto-update, installs to Applications. |
| iPhone / iPad | [App Store](https://apps.apple.com/us/app/mqttprobe-mqtt-client/id6822484688) | iOS 15+ and iPadOS 15+. |
| Linux | [MQTTProbe.AppImage](https://github.com/bluegrassiot/mqttprobe/releases/latest/download/MQTTProbe.AppImage) | `chmod +x` and run. WebKit and GTK are bundled; needs `libfuse2` on Ubuntu 22.04+. |
| Android | [APK on latest release](https://github.com/bluegrassiot/mqttprobe/releases/latest) | `mqttprobe-android-*.apk`. Sideload; allow unknown apps if prompted. |

Portable zips and web self-host builds are on the [latest release page](https://github.com/bluegrassiot/mqttprobe/releases/latest). On Apple devices the App Store is the simplest route; the macOS `.pkg` and `MQTTProbe-osx-Portable.zip` stay on Releases if you would rather install without the App Store.

The AppImage bundles WebKit, GTK, and GStreamer, so there is nothing to install first. On Ubuntu 22.04 and similar, install `libfuse2` because the AppImage runtime needs it:

```bash
sudo apt install libfuse2
# then:
chmod +x MQTTProbe.AppImage && ./MQTTProbe.AppImage
```

The Linux **zip** is a plain unpacked run and does not bundle those libraries, so install WebKitGTK instead:

```bash
sudo apt install libwebkit2gtk-4.1-0   # Debian/Ubuntu
```

For the desktop, Android, and iOS apps, connect to a broker after launch. For Docker or the self-hosted web app, finish first-run setup in the browser, then connect to a broker.

## App updates

Installed desktop builds can check GitHub Releases and update themselves. This applies to:

- Windows: `MQTTProbe-win-Setup.exe`
- macOS: `MQTTProbe-osx-Setup.pkg`
- Linux: `MQTTProbe.AppImage` (when installed via the release packaging that enables updates)

Portable zips, Docker, the self-hosted web binary, and Android do not use in-app updates. Install a newer release yourself for those. App Store builds on iPhone, iPad, and Mac update through the App Store.

### When an update is available

On startup, MQTTProbe checks for a newer release. If one is found, you get a short notice telling you to update from Settings.

![Placeholder: startup snackbar when an update is available](images/update-available-snackbar.png)

### Check and install from Settings

1. Open **Settings**.
2. Open the **About** section.
3. Click **Check for updates**.
4. If a version is available, click **Update to … and restart**. The app downloads the release, applies it, and restarts.

![Placeholder: Settings About section with Check for updates](images/settings-about-check-updates.png)

![Placeholder: Settings About section with Update to version and restart](images/settings-about-apply-update.png)

If you are already on the latest version, About shows "You're up to date."

You need network access to GitHub Releases for the check and download. If the check fails, the app keeps running on the current version.

## Quick start: Docker

Use Docker if you want MQTTProbe on a server, for shared team access, or next to other containers.

```bash
git clone https://github.com/bluegrassiot/mqttprobe.git
cd mqttprobe
docker compose up -d
```

Open http://localhost:8080 in your browser.

### Reaching it from another machine

Out of the box the container only answers to `localhost`. Browsing to it by the server's IP or hostname returns a **400 "Bad Request - Invalid Hostname"** page, and nothing appears in `docker compose logs` because the rejection is logged below the default level.

That is host filtering doing its job: MQTTProbe rejects any `Host` header it was not told to expect, which is what stops DNS-rebinding attacks. Tell it the name you actually browse to by creating a `.env` file next to `docker-compose.yml`:

```bash
MQTTPROBE_HOST=192.168.1.50
```

Use whatever goes in the address bar — an IP, a LAN hostname such as `mqttprobe.lan`, or a DNS name. Then recreate the container so it picks the value up:

```bash
docker compose up -d --force-recreate mqttprobe
```

The port you publish does not matter here; only the host part of the address is checked, so remapping the published port (`8095:8080`, say) still works once the name is allowed.

If MQTTProbe and the broker are on the same Docker network, set Host to the broker service name (for example `mosquitto`). You do not need to publish the broker port on the host for that path. See [Docker Deployment](05-Docker-Deployment) for TLS, LAN access, reverse proxies, and production Compose.

## Web first-run setup

1. Launch MQTTProbe in Docker or run the self-hosted web build, then open it in a browser.
2. On first launch you go to `/Setup`.
3. Create an admin username and password.
4. Open **Connections**, add a broker, and connect.

![The Setup Connection dialog shown when MQTTProbe is not connected to a broker](images/setup-connection-dialog.png)

For TLS, WebSocket, and subscriptions, continue with [Connection Setup](02-Connection-Setup). For where data lives on each platform and how secrets are protected, see [Security and Storage](08-Security-and-Storage).

### Signing in with an identity provider instead

Only the web-based app has app authentication. The web host (Docker and the self-hosted web binary) can use OpenID Connect instead of its local password, which suits shared or multi-user deployments. Set `Authentication:Mode` to `OIDC`, point it at your provider, and users sign in through Keycloak, Authentik, or any OIDC server. Access is granted by matching a claim in the ID token, so you control who gets in at the provider. Desktop, Android, and iOS apps have no app authentication.

Local mode and OIDC mode are independent. Switching to OIDC leaves any stored local password untouched, and switching back returns to it.

See [OIDC Authentication](09-OIDC-Authentication) for the web host's sign-in options.

## Configuration

Settings live in `config/appsettings.json`. Broker passwords are stored encrypted, not in plain text. See [Security and Storage](08-Security-and-Storage) for config paths on each platform and how secrets are protected.

On Linux and macOS, the config file is owner-only (mode 600) when that applies.

In Docker, config is kept in a named volume across restarts. Details are in [Docker Deployment](05-Docker-Deployment).

## Building from source

If you are developing MQTTProbe, see [Development](07-Development) for the solution layout, prerequisites, and common commands, and [CONTRIBUTING.md](https://github.com/bluegrassiot/mqttprobe/blob/main/CONTRIBUTING.md) for the PR process and code style.
