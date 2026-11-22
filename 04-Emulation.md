# Emulation

MQTTProbe has a built-in emulator so you can explore the app without setting up external clients. You can run Sparkplug B nodes that behave like real edge nodes, or generic nodes that publish plain messages.

## Before you start

Pick a broker connection first. You can use a real broker, the Docker Mosquitto service, or one of the public broker seeds (be mindful of shared namespaces on public brokers). Connect to it, then open the **Emulation** panel.

Emulator settings are saved per connection. If you disconnect, all running emulators for that connection stop automatically.

![The Emulation panel with several configured Sparkplug B nodes and a high-throughput warning](images/emulation-panel.png)

## Two node types

### Sparkplug B

A Sparkplug B node opens its own MQTT session using the connection settings you selected. It does not share the browser's MQTT client. That separate session is required so the broker can deliver **NDEATH** through the client's last will if the connection drops. Sharing one client across several emulated nodes would break that. Generic nodes do not need last-will death certificates, so they publish on the shared connection.

When running, it publishes:

- **NBIRTH** with all metric definitions (and optional aliases)
- **DBIRTH** for each device
- **NDATA** and **DDATA** on the publish interval
- **NDEATH** when you stop it

It also reports node-level health metrics like CPU, heap usage, thread count, uptime, publisher count, and publish cycle count.

While running, the emulated node answers node and device rebirth commands. A node rebirth republishes the NBIRTH and each DBIRTH in the same session with the same `bdSeq`, without sending an NDEATH first. A device rebirth republishes only that device's DBIRTH. The node must be connected to answer. You can send both commands from the [Sparkplug Nodes view](12-Sparkplug-Nodes-View).

Turn on **Use Metric Aliases** in the node config to have data messages carry alias numbers while birth messages keep the metric names.

### Generic MQTT

A generic node publishes through the same MQTT client the browser uses (the shared managed connection). It supports three payload formats:

- **JSON:** One message per device, with all metrics in the payload.
- **Plain text:** One message per metric.
- **Hex:** One message per metric, hex-encoded.

The topic template uses tokens: `{group}`, `{node}`, `{device}`, `{metric}`. The default is `{group}/{node}/{device}/{metric}`. For JSON format, the `{metric}` segment is dropped from the topic path since the metric names are already inside the payload.

Generic nodes publish at QoS 0 with no retain.

## Configuring nodes

### Node settings

| Setting | Description |
|---------|-------------|
| Type | `Sparkplug B` or `Generic MQTT` |
| Group ID | Group identifier, used by Sparkplug B and the `{group}` token |
| Node ID | Node identifier, used by Sparkplug B and the `{node}` token |
| Payload format | Generic only: `JSON`, `Plain text`, or `Hex` |
| Topic template | Generic only: topic path with `{group}`, `{node}`, `{device}`, `{metric}` tokens |
| Use Metric Aliases | Sparkplug B only: data messages use aliases, birth messages keep names |

### Device settings

| Setting | Description |
|---------|-------------|
| Device ID | Unique device identifier within the node |

### Metric settings

| Setting | Description |
|---------|-------------|
| Name | Metric name |
| Type | `Double`, `Int64`, or `Boolean` |
| Generator | How the value changes over time (see below) |

## Waveforms

The Generator field selects a waveform.

| Generator | What it does |
|-----------|--------------|
| Sine | Smooth wave between Min and Max over a period. |
| Ramp | Linear ramp from Min to Max and back. |
| Random walk | Drifts randomly by Step amplitude, stays within Min and Max. |
| Constant | Holds a fixed value. |
| Fixed | Always true or always false. |
| Toggle | Flips between true and false each cycle. |
| Random | Random true or false based on True probability. |

Common generator settings: Min, Max, Period (s), Step amplitude, Value, and True probability. Not every generator uses all of them.

## Publish interval

The publish interval controls how often each node sends data. The default is **500 ms** and the minimum is **50 ms**.

When the projected message rate reaches **200 messages per second or more**, MQTTProbe shows a high-throughput warning. The interval is disabled while emulation is running, so stop it before you change the interval. The rate depends on the node type:

- **Sparkplug B:** 1 (node metrics) plus the number of devices that have metrics, per tick.
- **Generic JSON:** Number of devices that have metrics, per tick.
- **Generic plain text or hex:** Total metric count across all devices, per tick.

Birth and death messages are not part of the steady-state rate projection.

## Managing nodes

- **Filter:** Limits the node list by Node ID or Group ID.
- **Add Node:** Creates a new node with a default device and metric. Edit it to add more devices and metrics.
- **Duplicate:** Copies an existing node (up to 50 copies in one operation). Useful when you want several similar emulators.
- **Delete:** Deletes a single node.
- **Remove All:** Clears every node from the emulator after confirmation.

The Start and Stop buttons run and stop all configured nodes. Config is saved with the connection, so it comes back the next time you use that connection.

## Example: temperature sensor

Here is a quick Sparkplug B setup:

1. Click **Add Node**. Set Type to `Sparkplug B`, Group ID to `Sparkplugs`, Node ID to `SensorNode1`.
2. Set the default device's Device ID to `TemperatureSensor`, or add a device with that ID.
3. Rename the default metric or add one named `Temperature`. Set Type to `Double`, Generator to `Sine`, Min to `60`, Max to `80`, and Period (s) to `10`.
4. Click **Start**.

You will see NBIRTH, DBIRTH, and NDATA messages in the message browser. The Sparkplug Nodes view will show your emulated node with live temperature data.
