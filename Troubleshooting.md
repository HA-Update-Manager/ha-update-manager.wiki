## How data updates

Updates/History refresh automatically as Home Assistant reports new information. Staging recomputes every
15 minutes. Community-vote data and a Zigbee device's own real firmware version are cached for up to an
hour, but refresh automatically too: once an hour for everything, and immediately the moment a specific
update becomes "ready" (just before an auto-install decision might get made). The panel's manual refresh
button still exists for "I want it right now", it's just no longer the only way to get fresh data.

## Timing

* **A pending update isn't showing as "ready" yet**: staging recomputes every 15 minutes, so it can lag
  the wait-days boundary by that much.
* **A History entry has no "Install method" row at all**: it wasn't installed by Update Manager itself,
  and no `update.install` call could be attributed to it either. Could be a device/app with its own
  auto-update entirely outside Home Assistant (e.g. a UniFi switch), or a real action taken through Home
  Assistant that just doesn't go through that service call (reimporting a Blueprint, say) -- those look
  identical here, so this row is left out rather than guessing which.

## Community voting

* **No vote controls show for an entity**: likely not identifiable for voting, see
  [Known limitations](Known-limitations).
* **An update still auto-installed despite a negative vote**: check the vote was on this exact jump, and
  that no trusted voter's "healthy" vote was in play (it always wins, see
  [How auto-install decides](How-auto-install-decides)).

## Repair issues

* **"My GitHub link has expired"**: only shown after two failed refreshes in a row. Re-link from the
  Settings tab, or wait: the next successful refresh clears it on its own too.
* **"An update seems stuck"**: it's running longer than usual without finishing. Only stops that one
  entity from holding up anything waiting behind it, doesn't cancel the install itself. The same
  "Stop waiting" action is also one click away from the entity's own detail dialog.

## Still stuck?

Check **Settings > System > Logs** (filter on "update_manager") for anything at warning level or above,
[open an issue](https://github.com/HA-Update-Manager/ha-update-manager/issues/new/choose), or ask in
[Discussions > Q&A](https://github.com/HA-Update-Manager/ha-update-manager/discussions/categories/q-a).
