Say **Update all** finds a whole pile ready at once: a few HACS integrations, a Zigbee2MQTT plug's firmware, two ZHA light bulbs' firmware, the Supervisor, and Home Assistant Core. Here's exactly what happens, step by step:

1. **The HACS integrations and the Zigbee2MQTT plug install right away**, all at once. Nothing above waits for anything here.
2. **The Supervisor installs right away too.**
3. **Home Assistant Core waits for the Supervisor** (only if the Supervisor also had its own update pending), then installs.
4. **The two ZHA light bulbs wait for Core**, then install, but not both at once: **one bulb at a time**, the second only once the first is confirmed done.

So the short version: **ordinary stuff and the Supervisor go immediately, Core goes next, ZHA firmware goes last and one device at a time.**

## The two separate rules behind this

**Rule 1: Core and ZHA firmware never run at the same time, Core always goes first.** A ZHA Zigbee firmware transfer runs inside Home Assistant Core's own process, so a Core restart happening at the same time could cut it off mid-air. Core goes first on purpose: a ZHA transfer is usually quicker, so letting it go first would delay Core every time, while this way a ZHA update waits at most one Core restart. The Supervisor has to already be current before Core (or Home Assistant OS) can update at all, so Core (and OS) wait for that too, automatically, whenever it applies. Nothing else shares either risk, so nothing else in step 1 waits.

**Rule 2: Zigbee devices on the same network always install one at a time**, ZHA or Zigbee2MQTT alike, regardless of the rule above. This is unrelated to restarting anything; it's about not overloading the Zigbee mesh by flashing several devices over the same radio at once. A lone Zigbee update, or the first of several, still goes immediately; only a second one already waiting its turn is actually paced.

## What you'll see, and what this doesn't apply to

A waiting update shows a "Waiting for X to finish" badge, naming exactly what it's waiting for. None of this applies to a single **Open update** click in the detail dialog, that always goes straight through, exactly like any other update in Home Assistant.
