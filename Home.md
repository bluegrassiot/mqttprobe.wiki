# MQTTProbe

MQTTProbe helps you monitor and test MQTT brokers. Browse live topics, inspect payloads, subscribe and publish, and work with Sparkplug B (decode plus a built-in emulator).

![The MQTTProbe message browser showing live Sparkplug B traffic from a public broker](images/message-browser.png)

Get MQTTProbe for iPhone, iPad, and Mac on the [App Store](https://apps.apple.com/us/app/mqttprobe-mqtt-client/id6822484688). You can also install a desktop or Android build from GitHub Releases, run it in Docker, or use a self-hosted web binary.

## Features

- Connect to brokers with TLS and WebSocket when you need them
- Browse topics, manage subscriptions, and inspect or set MQTT 5 publish properties
- Exclude noisy topic filters so matching messages never reach the pipeline
- Inspect Sparkplug B, CBOR, JSON, MessagePack, and binary payloads
- Chart live values from JSON, plain numeric payloads, or Sparkplug B metrics
- Use the Sparkplug Nodes view for topology, aliases, and rebirth
- Emulate Sparkplug B edge nodes or plain MQTT publishers
- Extend decoding with plugins for Protobuf schemas or your own payload formats
- Sign in with Keycloak, Authentik, or any OIDC provider on the web host
- Deploy with Docker and a reverse proxy when you want team access

For install options, see [Getting Started](01-Getting-Started).

## Documentation

Start with [Getting Started](01-Getting-Started) if you have not installed MQTTProbe yet.

- [Getting Started](01-Getting-Started): downloads, platforms, Docker, first-run setup, app updates
- [Connection Setup](02-Connection-Setup): connections, TLS, WebSocket, subscriptions, topic exclusions
- [Message Browser](10-Message-Browser): topic selection, timestamps, payloads, and MQTT 5 properties
- [Security and Storage](08-Security-and-Storage): where data lives, how secrets are protected
- [Message Decoding](03-Message-Decoding): built-in formats including CBOR, Sparkplug B payloads, and plugins for Protobuf and custom formats
- [Sparkplug Nodes View](12-Sparkplug-Nodes-View): topology, metrics, status, rebirth and reboot
- [Charts](13-Charts): live values, series settings, and exports
- [Emulation](04-Emulation): Sparkplug B and generic emulators
- [Plugins](11-Plugins): Protobuf schemas, ChirpStack decode, custom format plugins
- [Docker Deployment](05-Docker-Deployment): Compose, TLS, reverse proxy, persistence
- [Troubleshooting](06-Troubleshooting): common problems and fixes
- [Development](07-Development): architecture, clone, build and test commands
- [OIDC Authentication](09-OIDC-Authentication): web OIDC setup, Keycloak and Authentik recipes

## Source and support

- Website: [mqttprobe.com](https://mqttprobe.com)
- Source: [github.com/bluegrassiot/mqttprobe](https://github.com/bluegrassiot/mqttprobe)
- Issues: [GitHub Issues](https://github.com/bluegrassiot/mqttprobe/issues)
