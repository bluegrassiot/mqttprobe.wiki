# Sparkplug Nodes View

The Sparkplug Nodes view is a live picture of the Sparkplug B topology on the current connection. It builds itself from birth, data, and death messages as they arrive, so it only lists nodes that MQTTProbe has seen traffic from. Nodes, devices, metrics, aliases, and status all come from that traffic.

![The Sparkplug Nodes view with an online node selected, showing its metrics table and devices](images/sparkplug-nodes-view.png)

## Layout

- **Left panel:** nodes grouped by Group ID.
- **Right panel:** details for the selected node, including its metrics table and any child devices.

The view refreshes every second and also updates live as messages arrive.

## Filtering

- A dropdown filters the list by Group ID.
- A text filter searches on node ID. Device IDs and device names are not matched.
- A prune option hides offline nodes from the list. They reappear when a new NBIRTH arrives.
- You can also remove a single offline node manually.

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
| Name | Metric name. |
| Type | Protocol type in lowercase, such as `int32`, `float`, `bool`, or `string`. |
| Alias | Numeric alias, when the metric uses one. |
| Value | Current value. Float and double values are shown to 4 decimal places. |
| Updated | Time of the most recent value, in local time as HH:mm:ss. |

Metrics that arrive by alias are labelled once a birth message has supplied the alias map. See [Message Decoding](03-Message-Decoding#aliases) for how that mapping works.

## Rebirth and reboot

**Request rebirth** is always available in the node header, whatever the node status. It publishes:

- **Topic:** `spBv1.0/{groupId}/NCMD/{nodeId}`
- **Metric:** `Node Control/Rebirth` set to true
- **QoS:** 1

Each device row has its own **Rebirth** action, which publishes a DCMD setting `Device Control/Rebirth` to true.

A **Reboot node** action appears in the node header and stays disabled until **Allow node reboot** is enabled in **Settings > Sparkplug**. It sends a reboot command; whether the device actually restarts is up to the node.

The buttons publish commands. Incoming NCMD and DCMD traffic is never executed by MQTTProbe, and the node decides what to do with a request.

## Automatic rebirth

Automatic rebirth is off by default. When you turn it on in **Settings > Sparkplug**, MQTTProbe requests a birth for nodes that have sent data without one, and for sequence gaps that stay unresolved after the reorder wait.

Requests use the same NCMD as the button. The cooldown defaults to 30 seconds and can be set between 5 and 600 seconds. It applies to automatic requests only, not to ones you trigger yourself.

## Sequence tracking

The sequence panel for a node shows the expected and last received sequence number, plus any missing ranges. Its states are:

| State | What it means |
|-------|---------------|
| In order | Messages arrive in sequence, with no gaps. |
| Waiting for late messages | A gap was seen and the reorder wait is still running. |
| Unresolved gap | The reorder wait passed and the missing messages did not arrive. |
| Invalid | MQTTProbe cannot use the sequence number it received. |

The reorder wait is set in **Settings > Sparkplug** and can be 0 to 60000 ms. Traffic that never reaches the app, such as excluded topics, filtered messages, or rate-limited arrivals, can show up as gaps.

## Related

- [Message Decoding](03-Message-Decoding): detection order, Sparkplug B topic format and payloads
- [Emulation](04-Emulation): run Sparkplug B nodes to populate this view
- [Troubleshooting](06-Troubleshooting#sparkplug-b): Sparkplug problems and fixes
