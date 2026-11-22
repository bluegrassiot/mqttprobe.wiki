# Sparkplug Nodes View

The Sparkplug Nodes view is a live picture of the Sparkplug B topology on the current connection. It builds itself from birth, data, and death messages as they arrive, so it only lists nodes that MQTTProbe has seen traffic from. Nodes, devices, metrics, aliases, and status all come from that traffic.

From this view you can inspect metrics, add them to charts, request rebirths, and, when enabled, write metric values.

![The Sparkplug Nodes view with an online node selected, showing its metrics table and devices](images/sparkplug-nodes-view.png)

## Layout

- **Left panel:** nodes grouped by Group ID.
- **Right panel:** details for the selected node, including its metrics table and any child devices.
- **Header:** total and online node counts, an offline count when any node is offline, and **Prune offline** when at least one node is offline.

The view updates live as messages arrive and refreshes relative times every second.

## Filtering

- **Metric hierarchy** switches the metrics tables between a hierarchy and a flat list. It is on by default and applies to both node and device metrics.
- A **Group** dropdown filters the node list by Group ID.
- A text filter searches on node ID. Device IDs, device names, and metric names are not matched.
- **Prune offline** removes every offline node after confirmation. A node reappears when a new NBIRTH arrives.
- You can also remove a single offline node with the remove action on its row.

The metric hierarchy only changes how metrics are listed. To filter messages by an individual metric, use the [Message Browser](10-Message-Browser#filter-by-sparkplug-metric).

## Node status

| Status | What it means |
|--------|---------------|
| Online (green) | NBIRTH received, node is active. |
| Offline (red) | NDEATH received or connection lost. |
| Unknown (gray) | Neither online nor offline in the simple sense. |
| Stale (yellow) | Data has been seen (NDATA or DDATA), but MQTTProbe has not received an NBIRTH for this node. |

## Metrics

The metrics table for the selected node uses this column order.

| Column | Content |
|--------|---------|
| Name | Metric name, or a folder name in hierarchy mode. |
| Type | Protocol type in lowercase, such as `int32`, `float`, `bool`, or `string`. |
| Alias | Numeric alias, when the metric uses one. |
| Value | Current value. Float and double values are shown to 4 decimal places. |
| Updated | Time of the most recent value, using your message time setting. |
| Actions | **CHART** and write actions for metrics that support them. |

### Metric hierarchy

In hierarchy mode, each `/` in a metric name starts a new level. A folder row expands to the metrics in that branch and shows a count for them. Use the chevron to expand or collapse it. Paths with only one child are expanded for you the first time the table appears.

A row that is only a folder has no value of its own. When a name is both a metric and a prefix for other metrics, the row also shows its own type, alias, value, and updated time. Expand the branch to reach the individual metrics, where the actions apply to that exact metric.

Turn **Metric hierarchy** off for a flat list sorted by name. Flat mode also lets you sort by the Name column.

Select a device row to show that device's metrics. The device table uses the same hierarchy setting and actions.

Metrics that arrive by alias are labelled once a birth message has supplied the alias map. See [Message Decoding](03-Message-Decoding#aliases) for how that mapping works.

### Add a metric to a chart

A metric that MQTTProbe can chart has a **CHART** action. The action appears only when the metric's data type and current value can be plotted, so string and text metrics do not offer it.

Choose **CHART** to open **Add field to chart**. Set the line label, then add the series to an existing chart or create a new chart. The series uses the node's NDATA topic or the device's DDATA topic and the metric's exact full path, not the folder name. See [Charts](13-Charts) for series settings and exports.

## Metric writes

Writing metric values is off by default. Turn on **Allow metric writes** in **Settings > Sparkplug** to enable it. Until then, write actions are disabled and their tooltip points to the setting. Allowing writes does not enable reboot; reboot keeps its own setting.

When the setting is on, a pencil action appears on metrics that can be written, in both flat and hierarchy modes. A write is sent as an NCMD for a node metric or a DCMD for a device metric, carrying one metric with the data type from the current birth certificate.

### What can be written

The action is offered only for data types that have an editor:

| Data type | Value you enter |
|-----------|-----------------|
| `int8` to `int64`, `uint8` to `uint64` | A whole number within the range of the type. |
| `float`, `double` | A decimal number using `.` as the separator. |
| `bool` | `true` or `false`. |
| `datetime` | Unix time in milliseconds. |
| `uuid` | A UUID in the standard 8-4-4-4-12 form. |
| `string`, `text` | The exact text to send, including whitespace. |

Bytes, DataSet, File, Template, property set, and array metrics get no write action. Control metrics are also never writable through this action: `Node Control/Rebirth`, `Node Control/Reboot`, `Node Control/Next Server`, `Node Control/Scan Rate`, and `Device Control/Rebirth`, `Device Control/Reboot`, `Device Control/Scan Rate`. Rebirth and reboot keep their own controls.

### Requirements and safety

A write is sent only when all of these are true:

- **Allow metric writes** is on.
- The broker connection is live. Writes are not queued for a later reconnect.
- The metric is in the current birth certificate, so MQTTProbe knows its data type.
- The value fits the data type.

If a write cannot be sent, MQTTProbe does not publish the command. It reports the reason in a message, or keeps **Send** disabled when the value is invalid.

A write is a command to the edge node or device. MQTTProbe does not apply the value to its own table. The value shown updates when the node or device publishes new data. Because writes can change real equipment or process values, leave the setting off unless you need it, and check the metric and value before sending.

## Rebirth and reboot

**Request rebirth** is available in the node header whatever the node status. After confirmation, it publishes:

- **Topic:** `spBv1.0/{groupId}/NCMD/{nodeId}`
- **Metric:** `Node Control/Rebirth` set to true
- **QoS:** 0, not retained

Each device row has its own **Rebirth** action. After confirmation, it publishes a DCMD setting `Device Control/Rebirth` to true.

A **Reboot node** action appears in the node header and stays disabled until **Allow node reboot** is enabled in **Settings > Sparkplug**. It asks you to type `REBOOT` to confirm, then sends `Node Control/Reboot` on the node's NCMD topic. Whether the device actually restarts is up to the node.

Sparkplug commands are sent at QoS 0, are not retained, and carry no sequence number. The buttons publish commands. Incoming NCMD and DCMD traffic is never executed by MQTTProbe, and the node decides what to do with a request.

## Automatic rebirth

Automatic rebirth is off by default. When you turn on **Automatically request rebirth** in **Settings > Sparkplug**, MQTTProbe requests a birth for nodes that have sent data without one, and for sequence gaps that stay unresolved after the reorder wait. When a gap is the trigger, the request waits until the observation is complete.

Requests use the same NCMD as the button. The cooldown defaults to 30 seconds and can be set between 5 and 600 seconds. It limits automatic requests only; manual requests are never blocked by the cooldown. Manual rebirth still works when the setting is off.

## Sequence tracking

The sequence panel for a node shows the expected and last received sequence number, plus any missing ranges. Its states are:

| State | What it means |
|-------|---------------|
| In order | Messages arrive in sequence, with no gaps. |
| Waiting for late messages | A gap was seen and the reorder wait is still running. |
| Unresolved gap | The reorder wait passed and the missing messages did not arrive. |
| Invalid | MQTTProbe cannot use the sequence number it received. |
| Not enough data | No sequence has been observed yet. |

The reorder wait is set in **Settings > Sparkplug**, defaults to 5000 ms, and can be 0 to 60000 ms. Traffic that never reaches the app, such as excluded topics, filtered messages, or rate-limited arrivals, can show up as gaps.

## Related

- [Message Decoding](03-Message-Decoding): detection order, Sparkplug B topic format and payloads
- [Emulation](04-Emulation): run Sparkplug B nodes to populate this view
- [Troubleshooting](06-Troubleshooting#sparkplug-b): Sparkplug problems and fixes
