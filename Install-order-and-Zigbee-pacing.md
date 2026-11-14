Three separate things can make an update wait, and all three only ever apply when **Update all** (or several Install clicks close together) or auto-install triggers the install. None of them apply to opening Home Assistant's own native update dialog and clicking Install there directly. That goes straight through, exactly like clicking Install anywhere else in Home Assistant.

## Disruption order

Some updates restart something: Home Assistant Core itself or the Supervisor container. A couple of others don't restart anything themselves, but still run close enough to Core's own process that a Core restart can interrupt them mid-flight. Running two of these at the same moment is a real risk, not just noise: one of them can get cut off halfway through. So instead of letting **Update all** fire everything at once, these specific updates wait their turn, one at a time, regardless of which one happens to be more or less disruptive than the other:

- **Home Assistant Core itself**. Restarts Core's entire process.
- **The Supervisor container**. Restarts only itself, but that's still enough to disrupt any other Supervisor-managed add-on install happening at the same moment.
- **The board Home Assistant itself runs on** (e.g. a Raspberry Pi's own firmware). Kept isolated from every other firmware flash too, since a hiccup on the host's own low-level programmer while something else is mid-flash isn't something anyone can rule out with confidence. It doesn't reboot anything by itself either (the new firmware only takes effect after the next reboot anyway), so this is about keeping the flash itself undisturbed, not about a restart.
- **A Zigbee device managed by ZHA**. Easy to miss, but ZHA is a built-in part of Home Assistant Core's own process, not a separate add-on or a device's own onboard flash reached directly over the network. So a Core restart affects an in-flight ZHA firmware transfer exactly the same way it affects anything else running inside Core: it can cut it off mid-air, just like a Core update cutting itself off would.

Everything else (ordinary integration/add-on/card updates, device firmware that runs through its *own* separate process such as Zigbee2MQTT, Z-Wave JS, Matter Server, or a device's own onboard flash reached directly over the network like WLED, Shelly, ESPHome, UniFi, and Home Assistant OS itself) is never held back by any of this. None of those restart anything Home Assistant itself depends on at the moment they're actually installing, so there's no real risk in letting them run alongside each other, or alongside anything above, all at once.

Home Assistant OS specifically might look like it belongs in the list above (it's the most disruptive thing there is, a full host reboot), but installing it doesn't actually reboot anything on its own: it writes the new version in the background, then leaves the real reboot as a separate step you trigger yourself later (Settings shows a "Reboot required" prompt once it's ready). Since that install step shares nothing with a Core restart or a ZHA transfer, and the reboot itself happens whenever you get to it, entirely outside anything Update Manager (or Home Assistant itself) can plan around, holding it back here would only mean waiting with no real benefit.

## Supervisor comes first

Separately from the above, both a Home Assistant Core update and a Home Assistant OS update require the Supervisor to already be fully up to date first. This isn't Update Manager's own rule. It's enforced by Home Assistant itself: trying to install either one while Supervisor still has its own pending update would simply fail. Update Manager checks for this ahead of time and holds Core or OS back until Supervisor's own update is done, rather than letting that failure happen.

## Zigbee pacing

Separately again from both of the above, Zigbee devices sharing the same network (any two of them, ZHA or Zigbee2MQTT alike, not just devices of the same model) install one at a time, never several at once. This has nothing to do with restarting anything. It's about the Zigbee mesh itself: flashing firmware to several devices on the same radio at the same moment can overload it, destabilizing the whole mesh, not just the devices actually being updated.

A device only ever waits here because an *actual* second device on the same network is already installing. A single Zigbee update, or the first of a batch, always goes immediately. The next one in the same batch waits until the previous one is confirmed done, not for some fixed amount of time.

## What you'll see

An update waiting on any of the above shows the same "Waiting for X to finish" badge, naming the specific other update it's actually waiting on, not a generic "something's blocking this" message. From the detail dialog, you can cancel something still queued, or stop waiting on something tier-blocked if you'd rather not wait it out.

## What this doesn't apply to

Clicking **Open update** in the detail dialog opens Home Assistant's own native update dialog, and installing from there goes straight through. None of the three mechanisms above ever apply to that path. They're purely Update Manager's own mechanism for **Update all** and auto-install.
