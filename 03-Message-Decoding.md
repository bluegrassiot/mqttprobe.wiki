# Message Decoding

Inspect JSON, XML, MessagePack, CBOR, Sparkplug B, text, and binary payloads in MQTTProbe. Schema packages and custom plugins add decoding for more formats.

MQTTProbe detects the format automatically when a message arrives. Detectors are tried in priority order, and the first one whose decoder succeeds wins. If a detector matches but its decoder cannot read the payload, the next detector is tried.

## What each format shows

The table is in default priority order.

| Format | What you see |
|--------|--------------|
| Empty | Nothing. The payload had no bytes. |
| Sparkplug B | Parsed Sparkplug payload with metric names, aliases, timestamps, and values. Only used on topics that start with `spBv1.0`. |
| Protobuf | Fields from the schema mapped to that topic. Only active when a schema package is loaded and matches. Not used on `spBv1.0` topics. |
| MessagePack | Maps and arrays decoded into a tree. |
| CBOR | Maps, arrays, and scalars converted to JSON. Objects and arrays expand as a tree. |
| Binary | Hex, for payloads that are not valid UTF-8. |
| JSON | Objects and arrays, shown as a tree when the payload is valid JSON. |
| XML | Pretty-printed text when the payload is valid XML. |
| Hex text | A payload made only of hex digits with an even length is read as bytes, then shown as UTF-8 when possible and as hex otherwise. |
| Base64 text | A valid Base64 string of at least 16 characters and a length that is a multiple of 4 is read as bytes, then shown the same way. |
| Plain text | Any other UTF-8 payload, shown as it arrived. |

JSON detection looks for surrounding braces or brackets and only renders a tree when the content parses. MessagePack only accepts maps and arrays, so other values fall through. An empty map is valid in both MessagePack and CBOR and is read as MessagePack because it is tried first. A plugin detector can register at whatever priority it needs, including above the built-in formats.

## Protobuf and plugins

Protobuf is not decoded out of the box. Install a `protobuf-schemas` package that maps topic patterns to message types, then messages on those topics decode against the schema. Without a matching mapping the Protobuf detector steps aside and the payload lands in a later format, usually binary or plain text. Updating a package affects new messages only; stored messages keep the decoding they arrived with.

Plugins can add detectors and decoders for custom payload formats. See [Plugins](11-Plugins) for schema packages, the ChirpStack example, and platform details.

## CBOR payloads

CBOR is a binary format with JSON's data model plus a few types of its own. MQTTProbe converts each payload to JSON and shows it in the payload tree. Maps with text keys become objects, arrays become arrays, and scalars become JSON values.

Some values need a representation JSON does not have:

- Byte strings are shown Base64 encoded.
- Tags 0 and 1, which carry dates, become ISO 8601 strings when the value is a valid date.
- Tags 4 and 5, decimal and big float, are shown as numbers when they fit. Otherwise you get an object with `tag`, `exponent`, and `mantissa`.
- Other tags keep both parts, as in `{"tag":100,"value":"x"}`. The self-described tag 55799 is unwrapped.
- A map with non-text keys, or with repeated keys, is shown as an entries list so nothing is lost: `{"$cbor":"map","entries":[[1,"a"]]}`.
- `undefined` and simple values are marked, for example `{"$cbor":"undefined"}` and `{"$cbor":"simple","value":16}`.
- Non-finite floats appear as the strings `"NaN"`, `"Infinity"`, and `"-Infinity"`.

Detection needs the whole payload to be one valid CBOR item. A payload that is valid printable UTF-8 text, or a single empty byte string, is not treated as CBOR. A payload that starts with a CBOR text string is not detected as CBOR either.

If a payload passes detection but cannot be converted, the view shows hex instead of another format. This happens with very deep nesting or very large content. Conversion stops at 60 levels of CBOR nesting, one million items, 100,000 map entries, or 4,000,000 characters of JSON output.

## Sparkplug B payloads

![Message Details showing a decoded Sparkplug B NBIRTH payload with metric names and aliases](images/payload-viewer.png)

Sparkplug B payloads are shown as Protobuf text: field names from the spec, plus metric names when the payload carries them.

### Topic format

```
spBv1.0/{group_id}/{message_type}/{edge_node_id}[/{device_id}]
```

MQTTProbe parses the group, message type, node ID, and optional device ID. `STATE` topics are not used for topology.

### Message types

| Type | Who sends it | What it means |
|------|--------------|---------------|
| NBIRTH | Edge node | Node came online. Includes full metric definitions with aliases. |
| NDEATH | Broker (last will) | Node lost connection. |
| NDATA | Edge node | Periodic node data, often using aliases. |
| DBIRTH | Edge node | Field device came online. |
| DDEATH | Edge node | Field device went offline. |
| DDATA | Edge node | Periodic device data, often using aliases. |
| NCMD | Host app | Command to a node. You can see these in the message browser. |
| DCMD | Host app | Command to a device. You can see these in the message browser. |

Incoming NCMD and DCMD messages are displayed but never executed. MQTTProbe can publish a node or device rebirth for you from the [Sparkplug Nodes view](12-Sparkplug-Nodes-View).

### Aliases

Sparkplug B uses numeric aliases to keep payloads small. Birth messages (NBIRTH, DBIRTH) teach MQTTProbe the mapping between aliases and metric names for each node and device.

That map is used by the [Sparkplug Nodes view](12-Sparkplug-Nodes-View) to label values that arrive as alias only. The decoded Sparkplug payload keeps the alias numbers it received, so a field sent by alias stays an alias in the payload text. Metrics that arrive by alias before any birth are left out of the Nodes view until a birth supplies their names.

### STATE

`STATE` payloads are a plain UTF-8 string rather than Protobuf, so they appear as text.

## Related

- [Sparkplug Nodes View](12-Sparkplug-Nodes-View): topology, metrics, status, rebirth
- [Emulation](04-Emulation): publish Sparkplug B and generic test traffic
- [Plugins](11-Plugins): schema packages, custom detectors, ChirpStack example
- [Troubleshooting](06-Troubleshooting#sparkplug-b): decoding and Sparkplug problems
