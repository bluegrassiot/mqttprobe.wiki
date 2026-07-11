# Sparkplug B Decode

MQTTProbe decodes Sparkplug B messages on `spBv1.0/...` topics and builds a live Nodes view that shows your topology, metrics, and device status.

## Topic format

Sparkplug B topics follow this structure:

```
spBv1.0/{group_id}/{message_type}/{edge_node_id}[/{device_id}]
```

MQTTProbe parses the group, message type, node ID, and optional device ID from each message. `STATE` topics are ignored for topology purposes.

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

NCMD and DCMD show up in the message browser when you are subscribed, but MQTTProbe does not act on them as a host app (except that it can send a rebirth NCMD on your behalf, described below).

## Alias resolution

Sparkplug B uses numeric aliases to keep payloads small. Birth messages (NBIRTH, DBIRTH) teach MQTTProbe the mapping between aliases and metric names for each node and device. When later data messages send only an alias, MQTTProbe resolves the name for display.

The payload view shows resolved alias names when the mapping is known from a birth message.

## Sparkplug Nodes view

The Nodes view is a live picture of your Sparkplug B topology.

![The Sparkplug Nodes view with an online node selected, showing its metrics table and devices](images/sparkplug-nodes-view.png)

**Layout:**

- **Left panel:** Nodes grouped by Group ID.
- **Right panel:** Details for the selected node, including a metrics table and any child devices.

**Filters:**

- A dropdown to filter by Group ID.
- A text filter that searches on node ID (not device names).
- A prune option to hide offline nodes from the list. They reappear when a new NBIRTH arrives.
- You can also remove a single offline node manually.

**Node status:**

| Status | What it means |
|--------|---------------|
| Online (green) | NBIRTH received, node is active. |
| Offline (red) | NDEATH received or connection lost. |
| Unknown (gray) | Neither online nor offline in the simple sense. |
| Stale (yellow) | Never received NBIRTH, but has received data (NDATA or DDATA). MQTTProbe offers a Request Rebirth button for these nodes. |

The view refreshes every second and also updates live as messages arrive.

**Metrics table columns:**

| Column | Content |
|--------|---------|
| Name | Metric name |
| Data Type | Common type label (Int32, Float, String, Boolean, etc.) |
| Value | Current value. Float and double values are shown to 4 decimal places. |
| Alias | Numeric alias, if used. |
| Last Updated | Timestamp of the most recent value. |

## Rebirth

If a node is in the **Stale** state, a **Request Rebirth** button appears in the node detail panel. Clicking it publishes an NCMD that asks the node to send a fresh NBIRTH:

- **Topic:** `spBv1.0/{groupId}/NCMD/{nodeId}`
- **Metric:** `Node Control/Rebirth` set to true
- **QoS:** 1

MQTTProbe also watches for data on nodes that are not Online and can request rebirth automatically. There is a 30-second cooldown between automatic rebirth requests for the same node.

## Payload format detection

![Message Details showing a decoded Sparkplug B NBIRTH payload with metric names and aliases](images/payload-viewer.png)

When MQTTProbe opens a message in the payload browser, it detects the format in this order:

1. Empty (no payload)
2. Sparkplug B (topic starts with `spBv1.0/`)
3. MessagePack
4. Binary (non-UTF8 content)
5. JSON
6. XML
7. Hex
8. Base64
9. Plain text
