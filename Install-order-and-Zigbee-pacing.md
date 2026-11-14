If you have several updates ready at once, **Update all** (or clicking several Install buttons close together, or auto-install) doesn't just fire them all at the same moment. Here's what goes first:

| Update | When it installs |
|---|---|
| Everything ordinary: integrations, add-ons, cards, device firmware (Zigbee2MQTT, Shelly, WLED, ESPHome, ...), Home Assistant OS, the board's own firmware | Right away, never waits for anything |
| Home Assistant Supervisor | Right away |
| Home Assistant Core | Waits for the Supervisor first, if it has its own update too |
| A ZHA Zigbee firmware update | Waits for Core first, if Core is also ready |

So in short: **ordinary stuff first, then Supervisor, then Core, then any ZHA firmware update.** Core always goes before a ZHA update, never the other way around, so a device firmware update waits at most one Core restart instead of Core waiting on every device.

**Why wait at all:** a ZHA Zigbee firmware transfer runs inside Home Assistant Core's own process, so a Core restart happening at the same time could cut it off mid-air. Supervisor has to already be current before Core (or OS) can update at all, so trying it out of order would just fail. Nothing else above shares either of those risks, so nothing else waits.

**Separately:** Zigbee devices on the same network (ZHA or Zigbee2MQTT) always install one at a time, to avoid overloading the mesh, not to avoid a restart.

You'll see a "Waiting for X to finish" badge naming exactly what it's waiting for. None of this applies to a single **Open update** click, that always goes straight through.
