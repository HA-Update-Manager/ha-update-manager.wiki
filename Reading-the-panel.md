What the Updates tab, History tab, and the update-detail dialog actually show you.

## Updates tab

Each row's trailing badge tells you what's going to happen, and when:

* A download-icon pill with a time: will auto-install at that time (cancellable until then).
* A clock-icon pill with a time: ready, but waiting for you to install it by hand.
* A spinner or progress ring: installing right now.

The row's own status text underneath gives the fuller picture: **Ready to update**, **Discouraged**
(blocked by a community verdict), **Postponed** (either a staging wait, or a too-old HA Core, see
[Known limitations](Known-limitations)), **Skipped**, or **Installing…**. A status ending in "(always
manual)" means this entity is on the always-exclude list, see [Settings reference](Settings-reference).

## The update-detail dialog's timeline

Clicking an entity opens a dialog with a visual timeline of that one update's lifecycle, roughly top to
bottom:

1. **Update available** — the version jump and its size, plus any community-vote info and report
   controls.
2. **Ready to update** — shown dimmed while still waiting (with a "Force ready" shortcut), or as
   **Skipped** instead if you've used Home Assistant's own "Skip this version" on it (with an "Undo skip"
   action).
3. One of:
   * **Postponed** — a manual install already failed because Home Assistant itself needs to be newer
     first; shows your current version next to the required one.
   * **Managed by Home Assistant** — its own per-entity "Auto update" toggle is on, so Update Manager
     steps back entirely.
   * **Auto-install** — a scheduled time (cancellable), or a warning that it's held back by the community
     verdict for now.
4. **Installing** — only shown while genuinely queued behind Zigbee pacing or the safe install order (see
   [Known limitations](Known-limitations)), with its own Cancel action.

The dialog's own "Open update" button opens Home Assistant's native update dialog for the actual install
click; it doesn't install anything itself.

## History tab

Entries are grouped into Today, Yesterday, This week, This month, and Earlier. A download-icon badge on
an entry means it auto-installed; hovering it (or opening the entry) shows why: by your own size/wait
rules, a trusted voter's vote, or the always-auto-install list. No badge means it was installed manually,
or externally (outside Home Assistant entirely, e.g. a device with its own separate auto-update).
