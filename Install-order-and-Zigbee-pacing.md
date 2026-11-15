Say **Update all** finds a mixed pile ready at once: a few Marketplace apps, three Zigbee2MQTT plugs' firmware, two ZHA light bulbs' firmware, the Supervisor, and Home Assistant Core.

**Almost all of it starts at the same moment, not one group after another:**
- The Marketplace apps install immediately, with one narrow exception: two of them installing at the exact same instant briefly wait for each other, to protect a backup step they share. Anything else here never waits for a Marketplace app, and a Marketplace app never waits for anything else here.
- The three Zigbee2MQTT plugs each start too, but pace themselves one at a time on their own Zigbee network (see Rule 2 below). That pacing runs on its own, alongside everything else here, it has nothing to do with Core or the Supervisor.
- The Supervisor installs immediately.

**Only two specific things actually wait on each other:**
- Home Assistant Core waits for the Supervisor, but only if the Supervisor also had its own update pending.
- The two ZHA light bulbs wait for Home Assistant Core, and then pace themselves one at a time too (same Rule 2).

Nothing here needs to finish before anything else starts, except those two waits.

## The two rules behind this

**Rule 1: Core and a ZHA firmware update never run at the same time, and Core always goes first.** A ZHA Zigbee firmware transfer runs inside Home Assistant Core's own process, so a Core restart happening at the same time could cut it off mid-air. Core goes first on purpose: a ZHA transfer is usually quicker, so letting it go first would delay Core every time, while this way a ZHA update waits at most one Core restart. The Supervisor has to already be current before Core (or Home Assistant OS) can update at all, so Core (and OS) wait for that too, automatically, whenever it applies. Nothing else shares either risk, so nothing else waits for Core or the Supervisor.

**Rule 2: Zigbee devices on the same network always install one at a time**, ZHA or Zigbee2MQTT alike, regardless of Rule 1. This is unrelated to restarting anything, it's about not overloading the Zigbee mesh by flashing several devices over the same radio at once. A lone Zigbee update, or the first of several, still goes immediately; only a second one already waiting its turn is actually paced, and a ZHA network and a Zigbee2MQTT network each pace themselves separately.

## What you'll see, and what this doesn't apply to

A waiting update shows a "Waiting for X to finish" badge, naming exactly what it's waiting for. None of this applies to a single **Open update** click in the detail dialog, that always goes straight through, exactly like any other update in Home Assistant.
