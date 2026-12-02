Say **Update all** finds a mixed pile ready at once: a few Marketplace apps, three Zigbee2MQTT plugs' firmware, two ZHA light bulbs' firmware, the Supervisor, and Home Assistant Core.

**Almost all of it starts at the same moment:**
- The Marketplace apps install immediately, with one narrow exception: if any one of them (or anything
  else) triggers a real Home Assistant backup, every other install, whatever its tier, waits for it to
  finish, however long that takes.
- The three Zigbee2MQTT plugs each start too, but pace themselves one at a time on their own Zigbee network (see Rule 2 below).
- The Supervisor installs immediately.

**A few specific things actually wait for something else:**
- Home Assistant Core waits for the Supervisor, but only if the Supervisor also had its own update pending.
- Home Assistant Core also waits for Home Assistant's own backup lock, same as everything else, and, as a
  fallback for the brief moment just before that lock itself catches up, for any already-installing
  "safe"-tier app in general (not just a Marketplace one), capped at 3 minutes so a stuck one can never
  hold Core up forever.
- The two ZHA light bulbs wait for Home Assistant Core, and then pace themselves one at a time too (same Rule 2).

## The two rules behind this

**Rule 1: Core always installs before a ZHA firmware update, waits for Home Assistant's own backup lock, and briefly for an already-installing "safe"-tier app as a fallback.** A ZHA Zigbee firmware transfer runs inside Home Assistant Core's own process, so a Core restart happening at the same time could cut it off mid-air. Core goes first on purpose: a ZHA transfer is usually quicker, so letting it go first would delay Core every time, while this way a ZHA update waits at most one Core restart.

Separately, Home Assistant itself pauses every install, system-wide and whatever its tier, while it's genuinely creating a backup, however long that takes, regardless of who or what triggered it. Every install respects that same lock. An ordinary "safe"-tier app's own install can trigger that identical backup too, not just Core's, so there's also a capped, 3-minute fallback wait for any already-installing "safe"-tier app in general, for whatever a brand-new backup hasn't had the chance to be reflected in yet. The Supervisor has to already be current before Core (or Home Assistant OS) can update at all, so Core (and OS) wait for that too, automatically, whenever it applies.

**Rule 2: Zigbee devices on the same network always install one at a time**, ZHA or Zigbee2MQTT alike. This is about not overloading the Zigbee mesh by flashing several devices over the same radio at once. A lone Zigbee update, or the first of several, still goes immediately; only a second one already waiting its turn is actually paced, and a ZHA network and a Zigbee2MQTT network each pace themselves separately.
