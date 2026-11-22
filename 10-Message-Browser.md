# Message Browser

The Browser tab is where you watch traffic. The topic tree on the left is the filter, and the message list on the right shows what MQTTProbe has stored for the topics you select. Opening a message replaces the list with its details, including any MQTT 5 properties it carried.

## Layout

- **Topics** lists the topic tree for the current connection. The T count is topics below a row, and M is messages in that row's topic and below it.
- **Messages** is the stored history for the current selection, newest first by default. Click the time column header to reverse the order.
- The header chip shows how many root topics are in the tree. A filter box narrows the tree, and the expand and collapse buttons apply to every branch.
- **Message Details** opens in place of the list. Use the back arrow or Escape to return.

When Sparkplug grouping is on, the tree groups traffic by namespace, group, node, device, and message type. A grouping row is not a real MQTT topic, but selecting it selects the real topics beneath it. The grouped indicator above the tree names the setting.

## Select topics

Multi-select is on by default. Each topic row has a checkbox, and clicking the row or its checkbox toggles that branch:

- Selecting a topic selects it and every topic below it. Child rows show as checked through the parent and cannot be unchecked on their own. Clear the parent to change them.
- Selecting children individually leaves their parent in a mixed state. Selecting the parent replaces those child selections with the parent branch.
- **Select all** checks every root topic. Clicking it again when the whole tree is checked clears the selection.
- A checked set is one filter: the message list shows the combined messages for all selected branches. Selecting a Sparkplug node, device, or message type works the same way at that scope.

Turn off **Enable multi-select in the topic tree** under **Settings > Appearance** to use single-topic browsing. Clicking a topic then selects that topic alone, and the bulk toolbar still offers **Clear messages** and **Exclude topic** for the topic you are browsing.

### Filter by Sparkplug metric

With Sparkplug grouping on, expand a node or device and open its **Metrics** branch. Select an individual metric to filter the message list to messages that contain it. Use **Clear metric filter** above the list to return to topic browsing.

### On phones

The tree moves into a **Topics** picker. Choose one or more branches, then press **Show messages** to close the picker. When a selection exists, the toolbar shows a compact count with an **Actions** menu for **Clear messages** and **Exclude topics**, plus **Topics** to reopen the picker.

## Time display

The **Time** control above the message list changes the time column. It is a menu with three modes:

| Mode | What the column shows |
|------|-----------------------|
| Clock | When each message arrived. |
| Elapsed | Time since the first message in the current buffer. The first message is 0. |
| Delta | Time since the previous message in receive order. Choose **All topics** or **Same topic** for the comparison. |

Clock is the default. **Settings > Time** sets the time zone and clock format for the whole app:

- **Time zone:** **Local (this device)** by default, or **UTC**. Local follows the device running MQTTProbe, not the broker or server.
- **Clock format:** 24-hour by default, or 12-hour. Milliseconds are always shown.

Delta defaults to **All topics**. When there is no earlier message to compare with, the column shows a dash and its tooltip explains why. Message times stay stored as UTC instants; changing the display does not rewrite data.

The same **Time** menu appears in Message Details. The **Received** row there always shows the full clock time, date, zone token, and relative age, whatever mode the list uses.

## Read a message

Select a row to open Message Details. The toolbar has previous and next arrows for stepping through the current list, and the metadata panel shows:

| Field | Detail |
|-------|--------|
| Topic | Topic name, with a copy button. |
| Received | Full date and time with a zone token, plus relative age. |
| QoS | Delivery quality of service. |
| Retained | Whether the broker marked it as retained. |
| Format | The decoder that handled the payload, when one applies. |

Below those fields, any MQTT 5 properties the message carried are listed. The payload pane shows JSON as a tree, XML formatted as text, a large number or boolean value, or decoded text and hex for other content. Use the payload copy button for the payload alone, or **Copy full message** for the whole message as JSON.

Drag the divider between the metadata and the payload to resize the payload pane. Double-click the divider to restore the default split.

### MQTT 5 properties in received messages

These fields appear only when the message arrived over an MQTT 5 connection and actually carried the property:

| Property | How it is shown |
|----------|-----------------|
| Content type | The exact string, or `(empty)` when it was sent with no content. |
| Payload format | **UTF-8 text** or **Unspecified**. |
| Expiry | Seconds, with a readable duration for longer values. For example, `300 s (5m)`. |
| Response topic | The response topic name. |
| Correlation data | Readable UTF-8 text when possible, otherwise `0x...` hex with the byte count. |
| User properties | A name and value table. Repeated names keep their original order. |

Empty content type, response topic, and correlation data are shown as `(empty)` rather than hidden, so a zero-length value is distinguishable from a missing one. MQTT 3.1.1 messages do not carry these properties.

## Publish with MQTT 5 properties

The **Publish** tab shows an **MQTT 5 properties** panel when the selected connection uses MQTT 5. The panel starts collapsed and opens automatically when properties are already set. Its chip counts the properties that will be sent.

| Control | Behavior |
|---------|----------|
| Content type | Sent as entered. Empty means no content type. |
| Payload format | **Unspecified** or **UTF-8 text**. This tells subscribers how to read the payload; the payload itself is always sent as UTF-8. |
| Message expiry (seconds) | Whole seconds from 0 to 4,294,967,295. Empty or 0 sends no expiry. |
| Response topic | Must be a topic name without `+` or `#`. |
| Send correlation data | Off sends none. On with an empty value sends a zero-length value. |
| Correlation encoding | **Text** sends UTF-8 and keeps whitespace. **Hex** accepts hex digits with an optional `0x` prefix. |
| User properties | Up to 50. Names cannot be blank; values may be empty and keep their whitespace. Repeated names are sent in order. |

Add a user property with **Add** or Enter, and remove selected rows with **Remove**. **Clear** resets every property field. Publishing requires the **Operator** or **Admin** role.

On native builds and Windows, **Copy full message** in Message Details followed by **Paste from clipboard** in the Publish tab fills the form from that message. On an MQTT 5 connection, the received properties come across into the editor.

## Clear stored messages

Clearing removes stored history; it does not unsubscribe or change the topic tree rules.

1. Select one or more topic branches.
2. Press **Clear messages** in the selection toolbar. On a phone, open **Actions** first.
3. Check the listed topics in the confirmation dialog, then press **Clear messages** again.

The result reports how many stored messages were cleared from how many topics. Messages keep arriving on those topics afterwards. A clear cannot be undone. If the active connection changes while the dialog is open, MQTTProbe clears nothing and says so.

With multi-select off, the toolbar applies the same action to the topic you are browsing, including its subtopics.

## Exclude selected topics

Excluding a branch adds it to the connection's exclusions. Future matching messages are dropped, and stored data for those topics is cleared.

1. Select the branches to silence.
2. Press **Exclude topics**. On a phone, open **Actions** first.
3. Check the list and confirm.

The button is available to the **Operator** and **Admin** roles; other roles see it disabled. A selected Sparkplug node, device, or message type is translated to the matching scope, so you do not have to type filters by hand.

MQTTProbe reports the outcome per topic. Some entries may already be excluded, may fail validation, may hit the 500-entry limit, or may be saved without being applied because the connection changed. When the result has details, open **Details** in the report to see which topics landed in each group. If cleanup of stored history is incomplete, the exclusion is still active and the report says so.

Exclusions are saved with the connection profile. Manage the full list, filter syntax, and limits in [Connection Setup](02-Connection-Setup#topic-exclusions).

## Keyboard

These keys work without a modifier.

| Where | Keys |
|-------|------|
| Topic tree | Up and Down move between rows. Home and End jump to the first or last row. Right expands a branch or moves into it; Left collapses it or moves to the parent. Enter or Space toggles the row's selection. |
| Message list | Up and Down move the active row, Home and End jump to the ends, and Enter or Space opens the active message. |
| Message Details | Left and Right move to the previous or next message. Escape returns to the list. |
| Time menu and bulk **Actions** menu | Escape closes the menu. Tab also closes the Actions menu and returns focus to its button. |

Bulk confirmation dialogs put initial focus on **Cancel**, and Escape closes them.

## Related

- [Message Decoding](03-Message-Decoding): how payload formats are detected and displayed
- [Charts](13-Charts): plot numeric fields and plain numeric payloads
- [Sparkplug Nodes View](12-Sparkplug-Nodes-View): topology and metrics for Sparkplug traffic
- [Connection Setup](02-Connection-Setup#topic-exclusions): exclusions, filters, and limits
