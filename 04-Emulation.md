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

It also reports node-level health metrics like CPU, heap usage, thread count, uptime, publisher count, and publish cycle count. The emulated node responds to rebirth commands while running, and you can turn on **Use metric aliases** in the node config to have it use the Sparkplug B alias mechanism.

### Generic

A generic node publishes through the same MQTT client the browser uses (the shared managed connection). It supports three payload formats:

- **JSON:** One message per device, with all metrics in the payload.
- **PlainText:** One message per metric.
- **Hex:** One message per metric, hex-encoded.

The topic template uses tokens: `{group}`, `{node}`, `{device}`, `{metric}`. The default is `{group}/{node}/{device}/{metric}`. For JSON format, the `{metric}` segment is dropped from the topic path since the metric names are already inside the payload.

Generic nodes publish at QoS 0 with no retain.

## Configuring nodes

### Node settings

| Setting | Description |
|---------|-------------|
| Type | `SparkplugB` or `Generic` |
| Group ID | Sparkplug B group identifier |
| Node ID | Sparkplug B node identifier |
| Payload Format | Generic only: `Json`, `PlainText`, or `Hex` |
| Topic Template | Generic only: topic path with `{group}`, `{node}`, `{device}`, `{metric}` tokens |
| Use metric aliases | Sparkplug B only: include alias numbers in birth messages |

### Device settings

| Setting | Description |
|---------|-------------|
| Device ID | Unique device identifier within the node |

### Metric settings

| Setting | Description |
|---------|-------------|
| Name | Metric name |
| Value Type | `Double`, `Int64`, or `Boolean` |
| Waveform | How the value changes over time (see below) |

## Waveforms

| Waveform | What it does |
|----------|--------------|
| Sine | Smooth wave between Min and Max over a period. |
| Ramp | Linear ramp from Min to Max and back. |
| RandomWalk | Drifts randomly by Step Amplitude, stays within Min and Max. |
| Constant | Holds a fixed value. |
| FixedBoolean | Always true or always false. |
| Toggle | Flips between true and false each cycle. |
| RandomBoolean | Random true or false based on a probability. |

Common waveform settings: Min, Max, PeriodSeconds, StepAmplitude, ConstantValue, BooleanValue, TrueProbability. Not every waveform uses all of them.

## Publish interval

The publish interval controls how often each node sends data. The default is **500 ms** and the minimum is **50 ms**.

When the projected message rate goes above roughly **200 messages per second**, MQTTProbe shows a high-throughput warning. The rate depends on the node type:

- **Sparkplug B:** 1 (node metrics) plus the number of devices that have metrics, per tick.
- **Generic JSON:** Number of devices that have metrics, per tick.
- **Generic PlainText or Hex:** Total metric count across all devices, per tick.

Birth and death messages are not part of the steady-state rate projection.

## Managing nodes

- **Add Node:** Creates a new node with default settings. Edit it to add devices and metrics.
- **Duplicate:** Copies an existing node (up to 50 copies in one operation). Useful when you want several similar emulators.
- **Remove:** Deletes a single node.
- **Remove All:** Clears every node from the emulator.

Config is saved with the connection, so it comes back the next time you use that connection.

## Example: temperature sensor

Here is a quick Sparkplug B setup:

1. Click **Add Node**. Set Type to `SparkplugB`, Group ID to `Sparkplugs`, Node ID to `SensorNode1`.
2. Add a device with Device ID `TemperatureSensor`.
3. Add a metric named `Temperature`. Set Value Type to `Double`, Waveform to `Sine`, Min to `60`, Max to `80`, Period to `10`.
4. Click **Start**.

You will see NBIRTH, DBIRTH, and NDATA messages in the message browser. The Sparkplug Nodes view will show your emulated node with live temperature data.
