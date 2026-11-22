# Charts

Charts turn numeric fields from incoming messages into live line, area, or bar charts. A chart belongs to the connection it was created on, and each series follows one topic and one field in that topic's payload.

## Add a series

Start from a value rather than from an empty chart. There are three entry points:

- **Browser, JSON payload:** a chart icon sits beside numeric values in the payload tree. Numeric strings and booleans get the icon too.
- **Browser, plain numeric payload:** when the whole payload is a number, the payload pane shows it large with a **CHART** button. `23.5` and the quoted string `"23.5"` both count.
- **Sparkplug Nodes:** the chart icon beside a metric adds that metric.

The **Add field to chart** dialog asks for a **Line Label**, which defaults to the field name. If charts already exist, choose **Add to Existing Chart** and pick one, or **Create New Chart** and name it. With one existing chart, that chart is already selected. **Check for stale data** is off by default; turn it on to set a stale timeout, which defaults to 10 seconds. Leave it off for topics that only publish when a value changes.

Click a chart to choose it, or move through the chart list with the keyboard and press Enter or Space. **Create Chart** makes a new chart with this field as its first series; **Add Series** appends to the chosen chart.

### Paths for plain numbers

A series stores a topic and a field path. For ordinary JSON, the path uses dots for object fields and brackets for array positions, such as `sensor.temperature` or `readings[0].value`. Plain numeric payloads use the root path `$`, so they do not need to be wrapped in JSON before they can be charted. JSON `true` and `false` are recorded as 1 and 0.

Series match the exact topic they were added from, with no wildcard expansion. Missing fields and non-numeric values are skipped for that arrival rather than plotted as zero.

## Chart settings

Use **Configure New** in the Charts tab for an empty chart, or the pencil on a card to edit it. The dialog covers:

| Setting | Behavior |
|---------|----------|
| Chart name | Required, up to 100 characters. |
| Chart type | **Line** by default, or **Area** or **Bar**. |
| Max points per series | 10 to 5,000, default 500. Each series keeps its newest points up to this limit. |
| Time window | **Last 5 minutes**, **10 minutes**, **30 minutes**, **1 hour**, or **All retained points**. The default is all retained points. |
| Stale timeout | Off by default. When on, the card turns stale after its newest point is older than the timeout. |

The series review section lists each line with its display name, topic, and field path. Rename a line there, or remove it. A new chart starts without series if you create it from **Configure New**; add fields from Browser or Nodes.

A card header shows the chart name, series count, maximum points, any time window, and stale setting. The status chip reads **Waiting for data**, **Live**, **Stale**, or **Paused**, with the age of the newest point when there is one. Pause freezes the card's live updates; resume starts following new points again.

## Export

A download button appears in a card's header once it has series. It stays disabled until the chart is drawn, and its tooltip says why when it cannot open.

1. Press the download button. MQTTProbe captures the chart's current view and zoom.
2. Choose the series to include. All are selected by default; **Select all** and **Clear** change the set. The dialog shows each series color, topic and field path, and point count, and changing the selection does not change the chart.
3. Choose **CSV**, **PNG**, or **SVG**. CSV is selected first.
4. Press **Export**. The file downloads with a name built from the sanitized chart name and a UTC timestamp.

CSV is a wide table: timestamp, UTC offset, then one column per selected series in chart order. Spreadsheet apps may need a date import step for the timestamp column. PNG and SVG are images of the selected series using the captured view and zoom.

Export is not available in the Mac Catalyst build. The download button is hidden there.

## Time zone

Chart axes and the zone caption follow **Settings > Time**. The caption on the card shows the zone abbreviation; hover it, focus it, or tap it to see the full zone name and UTC offset. A range that crosses a daylight saving change shows both abbreviations.

## Saved charts and points

Chart definitions are saved with their connection and return when you switch back to it or reopen MQTTProbe. Collected points are held in memory for the running app, so a restart starts the charts empty and they fill from new messages.

Deleting a chart asks for confirmation and removes its definition. Deleting the connection removes its charts with it.

## Related

- [Message Browser](10-Message-Browser): open a payload and add a field to a chart
- [Sparkplug Nodes View](12-Sparkplug-Nodes-View): add a Sparkplug metric to a chart
- [Connection Setup](02-Connection-Setup#topic-exclusions): exclusions clear chart buffers for matching topics
