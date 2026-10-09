# Topic Exclusions

A topic exclusion tells MQTTProbe to ignore a topic filter. Matching messages are dropped before MQTTProbe spends any work on them, and anything already collected for those topics is cleared when you add the exclusion.

Use exclusions to quiet noisy broker trees such as `$SYS/#`, or to keep a high-volume telemetry family out of your message list and charts.

## What an exclusion does and does not do

**Does:**

- Drops matching incoming messages at the start of the pipeline. Payload decoding, storage, Sparkplug topology updates, and chart updates are all skipped.
- Clears data MQTTProbe already holds for matching topics. See [Adding an exclusion clears what is already there](#adding-an-exclusion-clears-what-is-already-there).
- Applies to every subscription that would receive those messages. You do not need to change your subscriptions.
- Persists with the connection profile, so it is reapplied on every connect.

**Does not:**

- Change what the broker sends. MQTTProbe stays subscribed and the broker keeps publishing; the messages are discarded on arrival. Exclusions are a processing filter, not an MQTT-level one.
- Reduce your broker's or MQTTProbe's network traffic for those topics.
- Bring anything back when you remove the exclusion. Traffic that arrived while the exclusion was active was never stored.

Excluded messages are counted on their own. The metrics panel in the shell bar has a **Messages excluded** counter under Processing, separate from **Messages processed** and **Messages dropped**.

## Where to manage exclusions

Exclusions appear in two places, and both edit the same per-connection list.

| Location | Scope |
|----------|-------|
| **Connections** > connection dialog > **On connect** tab | Saved on the connection profile. Applied whenever that connection is the active one, on every connect. |
| **Subscriptions** tab | The live session. Edits save straight to the active connection profile. |

Both show an **Excluded topics** panel: a count chip, a topic box, an **Add** button, and a table of current entries with multi-select **Remove**. The panel expands by itself when the list has entries in it.

Exclusions on the **On connect** tab are not affected by the **Auto-resubscribe on connect** toggle. They are a property of the connection, not of the on-connect subscription list.

If the connection is not saved yet, save it first. Exclusions belong to a named connection profile.

The exclusion editor is shown to the **Admin** and **Operator** roles. Everyone else sees the list read-only. In practice that is not much of a limit today: both a local web sign-in and an admitted OIDC sign-in are granted **Admin**, so any signed-in web user can manage exclusions.

To add one, type a filter and press **Add** or Enter. There is a `$SYS/#` preset chip that fills the box for you.

## Filter syntax

Exclusions use the same topic filter syntax as subscriptions.

| Filter | Matches |
|--------|---------|
| `spBv1.0/GB/Temperature` | That exact topic. |
| `spBv1.0/+/+/cmdstat` | `cmdstat` two levels below `spBv1.0`. |
| `$SYS/#` | Everything under `$SYS`. |
| `spBv1.0/GB/#` | Everything below that group. |
| `#` | Every topic. Useful for silencing a connection completely while you work. |

`+` matches exactly one topic level. `#` matches the level it sits on and everything below it.

## Limits and validation

| Rule | Detail |
|------|--------|
| Maximum entries | 500 per connection. |
| Maximum length | 65,535 **UTF-8 bytes**, not characters. This is the MQTT limit for topic names and filters, so multi-byte characters count for more than one. |
| Blank entries | Rejected. |
| Null characters | Rejected anywhere in the filter. |
| `#` placement | Only as a whole level, and only as the last level. `a/#/b` is invalid. |
| `+` placement | Only as a whole level. `temp+` is invalid. |
| Duplicates | Rejected. Matching is exact and case-sensitive. |

The same validation applies to subscriptions, so a bad filter is caught the same way in both editors.

Messages you may see:

| Message | Meaning |
|---------|---------|
| `Invalid topic` or `Invalid topic exclusion` | The filter failed syntax or length validation. |
| `Already excluded: <filter>` | The same filter is already in the list. |
| `Exclude limit (500) reached` or `Topic exclusion limit (500) reached` | The list is at the cap. Remove an entry first. |
| `Failed to save topic exclusions` | The connection profile could not be written, so the change was not applied. |
| `Exclusion applied, but clearing existing topic data failed` | The filter is active but some stored data for those topics could not be removed. |
| `Topic exclusion was removed before its existing data was cleared` | You removed the filter while its cleanup was still waiting on an in-flight message. |
| `Active connection changed; topic exclusion was not applied` | The active connection switched while the edit was being saved. |

## Adding an exclusion clears what is already there

This is the part to know before you type anything. Adding a filter immediately deletes the data MQTTProbe already holds for matching topics:

- Stored messages on those topics.
- Sparkplug B topology entries for those topics.
- Chart buffers for series pointing at those topics, and the discovered-field list for those topics.

The chart definitions themselves are kept. A chart configured for an excluded topic goes flat rather than disappearing, and it starts filling again if you remove the exclusion.

Because Sparkplug topology is cleared too, excluding a broad Sparkplug filter empties the **Sparkplug Nodes** view. Prefer a narrower filter, such as one family under a node, over `spBv1.0/#`.

## In-flight messages

A message that arrived just before you added the exclusion is still processed, but the cleanup waits for it to finish and then clears the result. There is no window where a message handled under the old rules survives in your message list.

If you remove an exclusion while that cleanup is still waiting, the cleanup completes without clearing anything, so you never end up with a half-applied state.

## Sparkplug and emulation

Exclusions filter what MQTTProbe **receives**. They do not stop emulators publishing, and traffic published by an MQTTProbe emulator can be excluded like any other traffic. If you are testing a Sparkplug node and its data is not arriving, check whether you have excluded the topics it publishes to.

## Persistence

Exclusions are stored per connection profile, alongside that connection's subscriptions, in `config/appsettings.json`. See [Security and Storage](08-Security-and-Storage) for where that file lives on each platform.

They survive restarts and are reapplied whenever the connection becomes the active one. On load, MQTTProbe keeps the first 500 entries that pass validation and ignores the rest, so a hand-edited file with more than 500 entries silently loads a truncated list.

Switching to another connection replaces the active set with that connection's exclusions. Reconnecting reloads the current connection's list.

## Related

- [Connection Setup](02-Connection-Setup): connections, TLS, client certificates, subscriptions
- [Sparkplug B Decode](03-Sparkplug-B-Decode): topics, payloads, and the Sparkplug Nodes view
- [Security and Storage](08-Security-and-Storage): where connection profiles are stored
- [Troubleshooting](06-Troubleshooting): other common problems and fixes
