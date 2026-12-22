Every entity Update Manager creates lives under its own "Update Manager" device.

## Status sensors

* One per status the Updates tab groups by: `sensor.update_manager_ready_to_update`, `_postponed`,
  `_skipped`, `_not_installable`. Each sensor's state is that status's own count, with affected entities
  listed in its attributes; point a `numeric_state` trigger at one directly, e.g. to notify when anything
  becomes Postponed.
* `sensor.update_manager_needs_manual_action` separately counts "Ready to update" entities that won't
  auto-install on their own, i.e. what's left for you to do yourself.
* `sensor.update_manager_scheduled_installs`/`sensor.update_manager_failed_installs` expose the exact
  same live lists the built-in "Scheduled updates"/"Failed updates" persistent notifications are built
  from (entity_id/to_version/execute_at, and entity_id/to_version/reason respectively), so an
  automation can read the same information those notifications show.

## Events

Fired on `hass.bus` for the three discrete moments an automation might want to react to:

| Event | Fired when | Data |
| --- | --- | --- |
| `update_manager_announced` | An auto-install countdown starts | `entity_id`, `from_version`, `to_version`, `release_url`, `execute_at` |
| `update_manager_installed` | An install completes, auto or manual alike | `entity_id`, `from_version`, `to_version`, `auto_installed`, `install_method`, `auto_install_reason`, `trusted_voter_usernames` |
| `update_manager_install_failed` | An auto-install's `update.install` call raised | `entity_id`, `to_version` |

Ongoing status is already covered by the sensors above; these events are only for the moments in
between. `install_method` is `auto`, `manual`, or `external`. `external` only ever means no
`update.install` call could be attributed to this install, not a confirmed fact about where it actually
happened: a device genuinely self-updating outside Home Assistant (e.g. its own separate auto-update
setting) and a real action taken through Home Assistant that simply doesn't go through that service call
look identical here.

## Native automation triggers (beta)

The same three moments above also show up directly in the automation editor's own trigger picker
(search for "Update Manager"), each with a native entity-target field to narrow it to specific update
entities, instead of a plain Event trigger with the raw event type and manual entity matching:

* **Scheduled auto-install**: same moment as `update_manager_announced`.
* **Installed**: same moment as `update_manager_installed`.
* **Install failed**: same moment as `update_manager_install_failed`.

Marked beta: built on a Home Assistant trigger API that's still young and can still change, so these
might need adjusting on a future Home Assistant release. Existing automations using them aren't expected
to break, but it's worth knowing before building something critical on top of them.

## Native automation conditions (beta)

Two conditions also show up directly in the automation editor's own condition picker (search for
"Update Manager"), each with a native entity-target field to pick which update entity to check right
now, instead of hand-rolling a template against this integration's own internal state:

* **Held back by community**: true when the targeted update is currently held back by a problematic
  community verdict.
* **Postponed**: true when the targeted update's pending auto-install is currently waiting for a newer
  Home Assistant Core version.

Picking more than one entity requires all of them to pass, not just one. Same beta status as the
triggers above, for the same reason.

## Actions

Available under Settings > Tools > Actions, for any automation that wants to read or act on an update
without the panel involved — whether that's reacting to `update_manager_announced` before a scheduled
auto-install proceeds, or checking/annotating any update at all, manual installs included:

| Action | Does |
| --- | --- |
| `update_manager.get_details` | An update's status, timeline (available since, ready at/since, scheduled auto-install time), community vote counts, and AI safety check result, all in one call. Add `release_notes: true` to also include the real compiled release notes, plus the entity's own warning/info messages. |
| `update_manager.set_custom_message` | Attach your own plain-text note to an update, e.g. after running your own check (an `ai_task` call, or anything else). Shown right in that update's detail dialog, and returned by `get_details`. An empty message clears it; a message is dropped automatically once a newer version comes along, or the update gets installed or skipped. |
| `update_manager.cancel_scheduled_install` | Cancels a scheduled auto-install for the entity's own current latest version. |

## Example: notify yourself for every scheduled auto-install

The same message the built-in persistent notification already shows, just on your phone instead. The
exact time comes first for a quick glance, the precise date/time after it as a fallback: a relative time
like "in 6 hours" goes stale once you actually read the notification later, the same reason the panel's
own status text sticks to absolute times instead of a countdown.

```yaml
automation:
  - alias: "Update Manager: notify on scheduled auto-install"
    trigger:
      - trigger: event
        event_type: update_manager_announced
    variables:
      device_name: >-
        {{ state_attr(trigger.event.data.entity_id, 'friendly_name') | regex_replace("\\s*Update$", "") }}
    action:
      - action: notify.notify  # replace with your own target, e.g. notify.mobile_app_your_phone
        data:
          title: "Scheduled update"
          message: >-
            Update Manager wants to update {{ device_name }} to version {{ trigger.event.data.to_version }}
            in {{ as_datetime(trigger.event.data.execute_at) | time_until }}
            (on {{ as_timestamp(trigger.event.data.execute_at) | timestamp_custom('%d-%m-%Y %H:%M') }}).
          data:
            url: /update-manager/updates
            clickAction: /update-manager/updates
```

## Example: notify yourself when something gets installed

Reuses the same `install_method`/`auto_install_reason` wording the History tab itself shows, so this
reads consistently with the panel:

```yaml
automation:
  - alias: "Update Manager: notify when something gets installed"
    trigger:
      - trigger: event
        event_type: update_manager_installed
    variables:
      device_name: >-
        {{ state_attr(trigger.event.data.entity_id, 'friendly_name') | regex_replace("\\s*Update$", "") }}
      reason: >-
        {{ {"trusted_voter": "a trusted vote", "rules": "your own rules", "whitelist": "the always-auto-install list"}.get(trigger.event.data.auto_install_reason) }}
    action:
      - action: notify.notify  # replace with your own target, e.g. notify.mobile_app_your_phone
        data:
          title: "Update installed"
          message: >-
            {{ device_name }} updated from {{ trigger.event.data.from_version }} to
            {{ trigger.event.data.to_version }}
            {%- if trigger.event.data.auto_installed %}
            (auto-installed, {{ reason }})
            {%- elif trigger.event.data.install_method == "manual" %}
            (installed manually)
            {%- endif %}.
          data:
            url: /update-manager/history
            clickAction: /update-manager/history
```

## Example: notify yourself when an install fails

Mirrors the built-in "Failed updates" persistent notification's own content:

```yaml
automation:
  - alias: "Update Manager: notify when an install fails"
    trigger:
      - trigger: event
        event_type: update_manager_install_failed
    variables:
      device_name: >-
        {{ state_attr(trigger.event.data.entity_id, 'friendly_name') | regex_replace("\\s*Update$", "") }}
    action:
      - action: notify.notify  # replace with your own target, e.g. notify.mobile_app_your_phone
        data:
          title: "Update failed"
          message: >-
            {{ device_name }} couldn't be updated to version {{ trigger.event.data.to_version }}. Check the
            Home Assistant logs, or install it manually.
          data:
            url: /update-manager/updates
            clickAction: /update-manager/updates
```

## Example: notify yourself when something needs a manual install

`sensor.update_manager_needs_manual_action` lists the affected entities in its own `entities` attribute
(`entity_id`, `installed_version`, `latest_version` each), so a notification can name them instead of
just giving a bare count:

```yaml
automation:
  - alias: "Update Manager: notify when something needs a manual install"
    trigger:
      - trigger: numeric_state
        entity_id: sensor.update_manager_needs_manual_action
        above: 0
    action:
      - action: notify.notify  # replace with your own target, e.g. notify.mobile_app_your_phone
        data:
          title: "Updates waiting on you"
          message: |-
            Ready, but won't auto-install on their own:
            {% for u in state_attr('sensor.update_manager_needs_manual_action', 'entities') -%}
            - {{ state_attr(u.entity_id, 'friendly_name') | regex_replace("\\s*Update$", "") }}: {{ u.installed_version }} → {{ u.latest_version }}
            {% endfor -%}
          data:
            url: /update-manager/updates
            clickAction: /update-manager/updates
```

Want one combined notification setup for all four, matching the built-in persistent notifications so
nothing is missed either way, with a notification that replaces itself instead of stacking, clears
itself once resolved, and an Install button right on the manual-install one?

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FHA-Update-Manager%2Fha-update-manager%2Fmain%2Fblueprints%2Fautomation%2Fupdate_manager%2Fnotifications.yaml)

These four examples stay deliberately simple.

Want to run an update's release notes through AI before letting it proceed? Update Manager now has that
built in: pick an `ai_task` entity in Settings (see [Settings reference](Settings-reference) and
[How auto-install decides](How-auto-install-decides)) and it reviews a scheduled auto-install's real
release notes on its own, no automation needed.

Want more control than that built-in check gives you, your own AI setup instead, or something else
entirely reacting to a scheduled auto-install? `update_manager.set_custom_message` lets your own
automation (an `ai_task` call, or any logic you like) attach a visible note to a specific update after
checking it yourself, whether that update ends up installing automatically or you install it by hand.
Combine it with `update_manager.cancel_scheduled_install` on the same `update_manager_announced` event if
you also want to block a risky auto-install outright, same as the built-in check does. Update Manager
stays deterministic and provider-independent either way. See
[Discussions > Show and tell](https://github.com/HA-Update-Manager/ha-update-manager/discussions/categories/show-and-tell)
for examples others have already built this way.
