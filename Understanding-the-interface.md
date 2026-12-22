What each tab, and the update-detail dialog, actually show you.

## Updates tab

Each row's trailing badge:

| Badge | Section | Meaning |
| :--- | :--- | :--- |
| ![Clock icon with a day and time](badge_updates_postponed_day_time.png) | `Postponed` | Its own wait period hasn't ended yet (or "very soon" with no time shown). No auto-install set up, so it'll still need a manual click once ready. |
| ![Pause icon with a Home Assistant version](badge_updates_postponed_core.png) | `Postponed` | Blocked until Home Assistant itself reaches that version. |
| No badge | `Ready to update` | Nothing scheduled: click Install yourself. |
| ![Download icon with a time](badge_updates_auto_install_time.png) | `Ready to update` or `Postponed` | Will auto-install at that time (cancellable). Under Postponed, that time is only a forecast, the wait period itself hasn't ended yet. |
| ![Download icon, no time](badge_updates_auto_install_ha.png) | `Ready to update` | Home Assistant's own per-entity "Auto update" is managing this one. |
| A spinner or progress ring | `Installing` | Right now. |

An entity on the always-exclude list still goes through the same Postponed wait as any other, "Always
manual" only changes whether it auto-installs once ready, not whether it waits first.

A second, separate pill can sit right next to that one, whenever anyone has already voted on this exact
version jump:

| Badge | Meaning |
| :--- | :--- |
| ![Thumb-up icon with a count](badge_updates_healthy.png) | This many healthy votes, no problematic ones reported. |
| ![Alert icon with a count](badge_updates_problematic.png) | This many problematic votes. Shown instead of the healthy count whenever there's at least one, even if healthy votes also exist. Doesn't change this row's own status text below: a problematic verdict only holds back *auto-install*, surfaced as a warning inside the detail dialog's own Auto-install step (see below), not as a different status here. |

The row's own status text underneath adds the rest: **Skipped** means you used Home Assistant's own
"Skip this version" on it. A line ending in "⋅ Always manual" means this entity is on the always-exclude
list, see [Settings reference](Settings-reference).

A Zigbee update's version numbers also show a real, human-readable firmware version in parentheses next
to the raw number Zigbee itself reports (e.g. "1.93.7"), once known, the same way in History and the size
badge.

Once there's nothing left to do here, a vote-nudge card shows up asking "How did this update treat you?":
picks a recent, unrated install of yours and offers the same one-tap vote buttons History rows already
have, or a Skip to move on.

## The update-detail dialog's timeline

Clicking an entity opens a dialog with a visual timeline of that one update's lifecycle, roughly top to
bottom:

1. **Update available**: the version jump and its size, plus any community-vote info and report
   controls. For a genuine Zigbee device, its real manufacturer and model show right under the entity's
   name (skipped when the name already says it), and a Spook blueprint-update entity is identified for
   voting the same way an app or device update already is. Skipped as its own step (folded into the next
   one) when there was no wait at all, e.g. a small update with no wait days configured.
2. **Ready to update**: shown dimmed while still waiting (with a "Force ready" shortcut), or as
   **Skipped** instead if you've used Home Assistant's own "Skip this version" on it (with an "Undo skip"
   action).
3. One of:
   * **Postponed**: this release needs a newer Home Assistant than you're running; shows your current
     version next to the required one.
   * **Managed by Home Assistant**: its own per-entity "Auto update" toggle is on, so Update Manager
     steps back entirely.
   * **Auto-install**: a scheduled time (cancellable), or a warning that it's held back by the community
     verdict for now. If an AI safety check is configured (see [Settings reference](Settings-reference)),
     this step also shows its outcome once there is one: passed, cancelled with its own short reason, or
     that the check itself failed.
4. **Installing**: only shown while genuinely queued behind Zigbee pacing or the safe install order (see
   [Known limitations](Known-limitations)), with its own Cancel action.

The dialog's own "Open update" button opens Home Assistant's native update dialog for the actual install
click; it doesn't install anything itself.

## History tab

Entries are grouped into Today, Yesterday, This week, This month, and Earlier. A download-icon badge
(<img src="badge_history_auto_installed.png" width="28" height="20" alt="Download icon">) on an entry means it auto-installed; opening the
entry shows why: your own size/wait rules, a trusted voter's vote, or the always-auto-install list. No
badge means it was installed manually, or Update Manager couldn't confirm how; opening the entry's own
"Install method" row shows which, when it's actually known.

## Settings tab

Covered on its own page: [Settings reference](Settings-reference).
