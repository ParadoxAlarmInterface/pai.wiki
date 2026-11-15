# Event filtering

Text/notification interfaces use `*_EVENT_FILTERS` and `*_MIN_EVENT_LEVEL`, where `*` is `PUSHOVER`, `PUSHBULLET`, `SIGNAL`, `GSM`, or `HOMEASSISTANT_NOTIFICATIONS`.

| Event kind | Meaning |
|---|---|
| `live` | Event sent by the panel |
| `change` | Property change derived from polling or a live event |

Prefer `live` for notifications when available to avoid duplicate live/change reports. Tags differ between native EVO, MG/SP, and PRT3.

## Tag filters

YAML example:

```yaml
PUSHOVER_MIN_EVENT_LEVEL: INFO
PUSHOVER_EVENT_FILTERS:
  - 'live,alarm,-restore'
  - 'trouble,-clock'
  - 'live,tamper'
  - 'live,arm'
  - 'live,disarm'
```

* List entries are **OR** alternatives; one matching entry is enough.
* Within an entry, required tags/conditions are **AND**.
* `-tag` excludes a tag.
* Matching is case-sensitive; use the tags/properties from your adapter.
* The event must also meet the minimum level.

| Filter | Meaning |
|---|---|
| `live,alarm,-restore` | Live alarm, excluding restores |
| `trouble,-clock` | Trouble event, excluding clock trouble |
| `live,zone,generated_alarm=True` | Live zone event with that property change |
| `live,generated_alarm=` | Any value change for `generated_alarm` |

Tags can include element types (`zone`, `partition`), event-specific tags, and live-event labels/names. Inspect `paradox/events/raw` and the release-branch [EVO](https://github.com/ParadoxAlarmInterface/pai/tree/master/paradox/hardware/evo), [MG/SP](https://github.com/ParadoxAlarmInterface/pai/tree/master/paradox/hardware/spectra_magellan), or [PRT3](https://github.com/ParadoxAlarmInterface/pai/tree/master/paradox/hardware/prt3) event/property maps.

**Development-only Digiplex:** the panel is polled and does not produce live event broadcasts. Add `change,alarm` (and `change,tamper` if wanted) to the notification interface's `*_EVENT_FILTERS`; a `live`-only filter will not fire. See [Digiplex limits](./Connection-methods#digiplex-development-only). Test notifications against actual status changes before relying on them.

## Levels

| Event level | Pushover priority |
|---|---|
| `NOTSET` | -2 (lowest) |
| `DEBUG` | -2 (lowest) |
| `INFO` | -1 (low) |
| `WARN` | 0 (normal) |
| `ERROR` | 1 (high) |
| `CRITICAL` | 2 (emergency) |

Use `WARN`, not `WARNING`, for `*_MIN_EVENT_LEVEL`. Those settings accept `DEBUG` through `CRITICAL`, not `NOTSET`. Pushover emergency notifications retry every 30 seconds for up to 3 hours.

## Legacy regexp filters

`*_ALLOW_EVENTS` / `*_IGNORE_EVENTS` are an alternative for native live events. **Clear `*_EVENT_FILTERS` before using them**; combining the two systems is rejected.

```yaml
PUSHOVER_EVENT_FILTERS: []
PUSHOVER_ALLOW_EVENTS:
  - '.*'
PUSHOVER_IGNORE_EVENTS: []
```

Regexp matching uses the event's internal key, not just the human-readable message. Prefer tag filters unless maintaining an existing regexp-based configuration.
