# Plugins

Plugins extend what MQTTProbe can decode. You can add a detector and decoder for a payload format the app does not know, add an encoder so the emulator can publish that format, contribute a topology extractor, or provide templates. Install and remove them from **Settings > Plugins**. Schema packages take effect without restarting the app.

There are two package kinds:

| Kind | Contains | What it does |
|------|----------|--------------|
| `protobuf-schemas` | `.proto` files and JSON manifests | Decodes Protobuf messages. Data only, no executable code. |
| `assembly` | One or more .NET DLLs | Runs plugin code that registers detectors, decoders, encoders, topology extractors, or template providers. |

Both are distributed as a `.zip`. A schema package can map many topics to many message types. An assembly package is the right choice when the format needs real parsing logic.

## Install a plugin

1. Open **Settings > Plugins**.
2. Choose the install action. On iOS, open the **Protobuf schemas** section and choose **Import schemas**. On every other platform, choose **Install plugin**.
3. Select the plugin `.zip` and wait for validation.

What happens next depends on the package kind:

- **Schema package:** the plugin appears as **Pending activation**. Press **Apply now** and it is live immediately. No restart is needed.
- **Assembly package:** the plugin appears as **Pending restart**. Restart the host process to load it. In web and Docker, restart the app or container, not the browser tab.

When you update a schema package, messages already in the store keep the decoding they were captured with. New arrivals use the new schemas.

Status values:

| Status | Meaning |
|--------|---------|
| Active | Loaded and in use. |
| Failed | The package did not load. Check the host logs. Built-in formats still work. |
| Disabled | Listed in `Plugins:DisabledPluginIds`. It stays on disk but its capabilities are not registered. |
| Pending activation | A schema package is installed or updated. Press **Apply now**. |
| Pending restart | An assembly package is installed or updated, or an active assembly was removed. Restart the host. |

Removing a plugin asks for confirmation. Schema removal applies immediately. Removing an active assembly needs a restart.

There are no enable or disable buttons in the UI. To disable a plugin's capabilities, add its plugin id to `Plugins:DisabledPluginIds` in the config and restart. If the host has no writable plugin folder, the install controls are hidden rather than shown disabled.

## Platform support

| Host | Schema packages | Assembly packages |
|------|-----------------|-------------------|
| Web and Docker | Yes | Yes |
| Desktop (Photino, Linux and macOS) | Yes | Yes |
| Windows app (MAUI) | Yes | Yes |
| Android (MAUI) | Yes | Installation is rejected. Assemblies bundled with the app can load. |
| iOS | Yes | Loading is skipped. |

On Android, upload a schema package as usual, but do not expect to install a code package through the UI. On iOS, only the Protobuf schema path is available. Some single-file builds cannot validate assembly packages, so use a regular build or preplace the DLLs if you need code plugins on that host.

Schema packages contain no executable code and are accepted even when binary packages are disabled.

## ChirpStack example

The repo includes a ready Protobuf schema package for ChirpStack v4. It covers application events and gateway traffic:

[samples/protobuf/chirpstack](https://github.com/bluegrassiot/mqttprobe/tree/main/samples/protobuf/chirpstack)

Download the [prebuilt ChirpStack package](https://github.com/bluegrassiot/mqttprobe/releases/download/v1.1.1/chirpstack-1.0.2.zip) and install it from **Settings > Plugins**. To build the zip from a clone instead, run this from the repo root:

```bash
python scripts/packaging/pack-plugin.py samples/protobuf/chirpstack
```

The script writes `chirpstack-1.0.2.zip` to the current directory. Install it, then press **Apply now**.

The package decodes Protobuf-encoded messages only. It cannot turn JSON payloads into Protobuf fields. If ChirpStack publishes JSON for these topics, use the JSON view instead. Configure the MQTT integration to use its Protobuf marshaler for the events you want to decode.

### Topic mappings

Application integration topics:

| Topic pattern | Message type |
|---------------|--------------|
| `application/+/device/+/event/up` | `integration.UplinkEvent` |
| `application/+/device/+/event/join` | `integration.JoinEvent` |
| `application/+/device/+/event/ack` | `integration.AckEvent` |
| `application/+/device/+/event/txack` | `integration.TxAckEvent` |
| `application/+/device/+/event/log` | `integration.LogEvent` |
| `application/+/device/+/event/status` | `integration.StatusEvent` |
| `application/+/device/+/event/location` | `integration.LocationEvent` |
| `application/+/device/+/command/down` | `integration.DownlinkCommand` |

Gateway topics:

| Topic pattern | Message type |
|---------------|--------------|
| `+/gateway/+/event/up` | `gw.UplinkFrame` |
| `+/gateway/+/event/stats` | `gw.GatewayStats` |
| `+/gateway/+/event/ack` | `gw.DownlinkTxAck` |
| `+/gateway/+/command/down` | `gw.DownlinkFrame` |
| `+/gateway/+/state/conn` | `gw.ConnState` |

Patterns are ordinary MQTT topic filters: `+` matches one level and `#` matches the rest. The first matching pattern wins, so put specific patterns before broad ones.

### Region prefix on gateway topics

ChirpStack gateway topics carry a region level in front, for example:

```
us915_1/gateway/008000000001fdbd/event/up
```

The leading `+` in `+/gateway/+/event/up` matches that region name. If your broker publishes gateway topics without the region level, add a second mapping for each message using the shorter form, such as `gateway/+/event/up`. One pattern cannot match both shapes.

Topic templates are configurable in ChirpStack. If you changed them, adjust the patterns to match the topics on your broker.

### What the decoded payload looks like

The payload view follows the Protobuf schema:

- Byte fields such as `phy_payload` are shown base64 encoded.
- Enum values are shown by their symbolic names.
- Field names keep their proto `snake_case` spelling.
- Fields absent from the message are omitted.
- Protobuf timestamps appear as objects with `seconds` and `nanos`.
- Map fields appear as an array of key and value objects.

Gateway `phy_payload` remains the encrypted LoRaWAN PHYPayload. The plugin does not decrypt LoRaWAN frames and does not run device codecs. Application `data` and `object` fields are whatever ChirpStack put there, so what you can read depends on your ChirpStack configuration.

## Write a Protobuf schema package

A schema package needs a manifest at its root, a schema manifest, and the `.proto` files:

```
acme-schemas/
  mqttprobe-plugin.json
  protobuf-schemas.json
  vendor/
    telemetry.proto
```

`mqttprobe-plugin.json` identifies the package. Use a lowercase id and a three-part version:

```json
{
  "id": "acme-schemas",
  "name": "ACME Schemas",
  "version": "1.0.0",
  "kind": "protobuf-schemas",
  "description": "Decodes ACME device telemetry.",
  "author": "Your name"
}
```

`protobuf-schemas.json` lists entry point files and the topic each message type handles:

```json
{
  "schemas": [
    {
      "files": [ "vendor/telemetry.proto" ],
      "topicPattern": "acme/+/telemetry",
      "messageType": "acme.Telemetry"
    }
  ]
}
```

Paths in `files` are relative to the schema set folder. Only entry points need listing. Imports are followed automatically, must stay inside the set, and cannot be absolute paths or use `..`. Repeating a file across entries is fine. Google well-known types such as `Timestamp` and `Struct` are available without shipping them.

After installation the set lives at `<pluginFolder>/protobuf/<set>/protobuf-schemas.json`. Only one child level under `protobuf` is scanned, so give each vendor or schema set its own folder. Keeping sets separate also avoids two vendors colliding on a path like `common/common.proto`.

Build the package with the same script:

```bash
python scripts/packaging/pack-plugin.py path/to/acme-schemas
```

Then install the zip and press **Apply now**. The zip must contain `mqttprobe-plugin.json` at its root, not inside a wrapping directory. Schema packages may contain `.proto`, `.json`, `.md`, and `.txt` entries. Do not put DLLs in a schema package.

Uploads are limited to 32 MiB compressed, 128 MiB expanded, 4000 entries, and a 100:1 compression ratio. Exceeding a limit fails the install with a specific message.

## Write a code plugin

Start from the CSV sample in the repo:

[samples/CustomDemoPlugin](https://github.com/bluegrassiot/mqttprobe/tree/main/samples/CustomDemoPlugin)

The sample targets `net10.0` and references the `MqttProbe.PluginContracts` project. Start with that project reference when building your own plugin.

Implement `IMqttProbePlugin` and register your services in `RegisterServices`. The sample registers a detector and a decoder under the same `FormatId` (`csv`), so both stages agree on the format. The same class can register an encoder for emulator support, a topology extractor, or a template provider.

Do not ship `MqttProbe.PluginContracts.dll` with your plugin. The host provides it and shares the assembly with the plugin load context.

Build and package from the repo root:

```powershell
dotnet build samples/CustomDemoPlugin -c Release
python scripts/packaging/pack-plugin.py samples/CustomDemoPlugin --dll samples/CustomDemoPlugin/bin/Release/net10.0/CustomDemoPlugin.dll
```

The first `--dll` is renamed to match the manifest id, so the package contains `sample-csv.dll`. Repeat `--dll` for any other runtime dependencies, but not for the contracts assembly. The command writes `sample-csv-1.0.0.zip`. Assembly packages can also include `.pdb` files, and the manifest must be at the zip root here as well.

Install it, accept **Pending restart**, and restart the host. The Format row then shows `CSV`, and the payload tree shows a JSON array of row objects. Without the plugin, the same CSV payload falls through to the plain text decoder.

## Where plugin folders live

| Host | Default plugin folder | Notes |
|------|-----------------------|-------|
| Web | `{ContentRoot}/Plugins` | `src/MqttProbe.Web/Plugins` when running from source |
| Docker | `/app/Plugins` | Volume `mqttprobe-plugins` |
| Desktop (Photino, Linux and macOS) | `{configDir}/plugins`, then `{app}/Plugins` | configDir is `~/.config/mqttprobe`, or `$XDG_CONFIG_HOME/mqttprobe` |
| Windows app (MAUI) | `{AppDataDirectory}/plugins`, then `{app}/Plugins` | `%LOCALAPPDATA%\Bluegrass IoT\com.bluegrassiot.mqttprobe\Data\plugins` |
| Android (MAUI) | app data `plugins` | Schema packages only from the UI. Bundled assemblies can load. |

The host scans these folders in order, and the first writable one receives installs from the UI. If `PluginFolders` is empty, the defaults above apply. Adding entries replaces the default list, so include the default paths if you still want them scanned. Schemas install under `<pluginFolder>/protobuf/<set>`, assemblies under `<pluginFolder>/<id>`.

You can also copy plugin files into a plugin folder by hand. Restart the host afterwards: folder changes are not watched automatically. See [Security and Storage: Where your data lives](08-Security-and-Storage#where-your-data-lives) for the config and data paths behind these locations.

## Trust and permissions

Assembly plugins run in the MQTTProbe process with the same privileges as the app. They are not sandboxed. On a web host, plugin code runs on the server and is shared by every signed-in user, so only install packages from sources you trust.

`Plugins:AllowBinaryPackages` set to `false` blocks new binary package installs. It does not prevent an already installed DLL, or one copied into a plugin folder by hand, from loading. Schema packages remain available because they contain no code.

`Plugins:DisabledPluginIds` is an operational switch, not a security boundary: an assembly plugin can be instantiated before its id is checked. Remove untrusted code from the plugin folders rather than relying on this setting.

## Configuration

Plugin settings live in the `Plugins` section of `appsettings.json`:

```json
{
  "Plugins": {
    "PluginFolders": [ "/srv/mqttprobe/plugins" ],
    "DisabledPluginIds": [ "sample-csv" ],
    "AllowBinaryPackages": true
  }
}
```

| Key | Default | What it does |
|-----|---------|--------------|
| `PluginFolders` | Platform defaults from the table above | Folders to scan and install into. Setting any entry replaces the defaults. |
| `DisabledPluginIds` | Empty | Plugin ids whose capabilities should not be registered |
| `AllowBinaryPackages` | `true` | Allow new binary package installs |

`PluginFolders` entries are path strings. They can be absolute. Relative entries resolve against the web content root, the desktop config root, or the MAUI app data directory, depending on the host.

For advanced cases, the `Overrides` array pins which plugin wins when more than one provides the same format and capability. Each entry has `FormatId`, `Capability`, and `PluginId`:

```json
{
  "Plugins": {
    "Overrides": [
      {
        "FormatId": "csv",
        "Capability": "Decoder",
        "PluginId": "sample-csv"
      }
    ]
  }
}
```

`Capability` is one of `Detector`, `Decoder`, `Encoder`, `TopologyExtractor`, or `TemplateProvider`. Omit the array unless you need to settle a conflict.

Restart the host after editing plugin configuration.

On Docker, the equivalent environment variable is:

```
Plugins__AllowBinaryPackages=false
```

## Troubleshooting

| Problem | What to check |
|---------|---------------|
| Install says the file is not a readable zip, or the manifest is missing | The zip is corrupt, or `mqttprobe-plugin.json` is not at the root. Rebuild the package without a wrapping folder. |
| Schema installed but messages still show as plain text or the wrong fields | The topic pattern does not match the real topic, the payload is not Protobuf, or `messageType` is wrong. Check the publisher format and the topic template. |
| Plugin stays at Pending activation | It is a schema package. Press **Apply now**. A restart is not required. |
| Plugin stays at Pending restart | It is an assembly package. Restart the host process. In web and Docker, restart the app or container, not just the browser. |
| Status is Failed | The DLL or a dependency did not load, or a schema failed to parse. Check the host logs. Built-in formats keep working. |
| Install controls are missing, or the host reports no writable plugin folder | No configured plugin folder is writable. Check the folder paths and, in Docker, that the `mqttprobe-plugins` volume is mounted at `/app/Plugins`. |
| Binary package is rejected | Binary packages are disabled on that host, or the platform does not accept them. Schema packages still install. |
| Old messages still decode the old way | Expected. Only new arrivals use newly applied schemas. |

More detail is in [Troubleshooting: Plugins](06-Troubleshooting#plugins), including the exact upload and validation errors.

## Related

- [Getting Started](01-Getting-Started): install options and first run
- [Docker Deployment](05-Docker-Deployment#plugins): plugin volume and binary package policy in Docker
- [Security and Storage](08-Security-and-Storage#where-your-data-lives): config and data paths
- [Troubleshooting](06-Troubleshooting#plugins): plugin errors and fixes
- [Development](07-Development): build, test, and sample projects
