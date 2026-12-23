# Home Assistant integration

Home Assistant discovers PAI entities over MQTT, whether PAI runs as an [add-on](./Home-Assistant), [Docker container](./Docker), or [Python service](./Manual).

## Enable discovery

1. Add/configure Home Assistant's **MQTT integration** under **Settings -> Devices & services**.
2. Connect PAI to the **same broker** and enable discovery:

```yaml
MQTT_ENABLE: true
MQTT_HOST: 192.168.1.2  # Or core-mosquitto where reachable
MQTT_USERNAME: pai
MQTT_PASSWORD: 'replace-me'
MQTT_HOMEASSISTANT_AUTODISCOVERY_ENABLE: true
```

3. Restart PAI. After panel detection and its first status update, inspect the MQTT integration for discovered devices/entities.

Keep `MQTT_USE_NUMERIC_STATES: false` (default). No manual MQTT entity definitions are required in `configuration.yaml`. Broker ACLs must allow PAI to publish to `homeassistant/...` as well as its own `paradox/...` topics.

## What gets discovered

| Entity | Availability |
|---|---|
| Alarm control panel per partition | Supported adapters; modes depend on the panel |
| Zone binary/numeric sensors | Selected available properties |
| Zone bypass switch | Include `bypassed`; not supported through PRT3 |
| Onboard PGM switches | Where the adapter exposes PGM status/control |
| EVO module PGM switches | Configure [module addresses](./Module-PGMs); optimistic state |
| System measurements and trouble sensors | As exposed by the panel; supported adapters publish top-level troubles |
| PRT3 utility-key buttons | Explicitly configured [utility keys](./PRT3#utility-key-buttons) |
| PAI runtime status sensor | Shows connection/runtime status |

Module PGM mappings and PRT3 utility-key discovery mappings are **not configurable in the stable add-on**. The table describes core PAI capabilities; see [add-on limitations](./Home-Assistant#version-and-supported-settings).

### Entity naming

Both options below are available in the current stable add-ons:

| Setting | Default | Effect |
|---|---|---|
| `MQTT_HOMEASSISTANT_ENTITY_PREFIX` | `''` | Prefix discovered entity names; supports `{serial_number}` and `{model}` |
| `MQTT_PREFIX_DEVICE_NAME` | `false` | Add the panel identifier to device names |

For example, `MQTT_HOMEASSISTANT_ENTITY_PREFIX: 'Paradox {serial_number} '` distinguishes multiple panels. These are display-name settings, not MQTT base-topic settings. Keep separate instances on distinct base topics as well.

### Zone device layout

Each zone's entities now share a **zone device** linked to the parent panel. Zone entity unique IDs are unchanged, preserving entity IDs/history unless you rename the zone or change its key.

Panel identifiers now use the panel serial only. Check device associations and **device-based automations** after upgrading. Automations that scan only the parent panel's `device_entities(...)` no longer include the child zone devices.

## Add zone or partition properties

These lists select separate discovered property entities; the property must also exist in your panel's status.

```yaml
HOMEASSISTANT_PUBLISH_PARTITION_PROPERTIES:
  - target_state
  - current_state
  - entry_delay
  - exit_delay
HOMEASSISTANT_PUBLISH_ZONE_PROPERTIES:
  - open
  - tamper
  - bypassed
  - rf_low_battery_trouble
```

`bypassed` creates a switch rather than a binary sensor. Omit it for PRT3. See [MQTT states](./MQTT-Interface#states-and-status).

<a id="homeassistant-keypad"></a>
## Keypad and alarm card

`MQTT_HOMEASSISTANT_CODE` configures the **Home Assistant MQTT alarm entity's code**, not the panel PC password or PRT3 user code:

```yaml
MQTT_HOMEASSISTANT_CODE: '1234'
```

This code gates commands sent by the HA entity; it does **not** authenticate direct publishes to PAI's basic control topics. Protect those with broker ACLs.

Without a code, discovery sets arm/disarm/trigger code requirements to false. With a code, Home Assistant's MQTT alarm defaults apply; see the [MQTT alarm documentation](https://www.home-assistant.io/integrations/alarm_control_panel.mqtt/).

PAI exposes one global code, not per-partition `code_arm_required` / `code_disarm_required` options. For different policies, manage the MQTT alarm entities separately using Home Assistant's documented configuration; do not assume changing display attributes changes command validation.

Choose supported arming modes in the [alarm panel card](https://www.home-assistant.io/dashboards/alarm-panel/). Native EVO has no `arm_sleep`; PRT3 maps night requests to instant mode and reports that as `armed_home`.

## Remove unused entities

1. Stop PAI and back up its configuration.
2. Set [LIMITS](./Configuration#limits-and-performance) to load only the elements you need.
3. In MQTT Explorer or another broker tool, inspect discovery configs under:
   `homeassistant/<component>/<panel-serial>/<entity-id>/config`.
4. Delete **only the unwanted retained configs for your panel**, or publish an empty retained payload to those exact topics.
5. Restart PAI and check discovery.

Do not delete the whole `homeassistant` tree: it may contain unrelated integrations. Changing limits alone does not remove retained discovery messages.

## Automations

Prefer actual entity IDs and state triggers instead of parsing fixed offsets in English event messages.

```yaml
alias: Alarm triggered
triggers:
  - trigger: state
    entity_id: alarm_control_panel.partition_area_1
    to: triggered
actions:
  - action: persistent_notification.create
    data:
      title: Alarm
      message: The alarm partition was triggered.
mode: single
```

Replace the entity ID with yours. For event-specific notifications, subscribe to `paradox/events/raw` and inspect the JSON fields your adapter publishes (`level`, `message`, `change`, etc.). On EVO panels you can trigger on the numeric `major` / `minor` codes instead; see [EVO event codes](./EVO-event-codes) for their meaning and automation examples.

## No entities or unavailable states?

Check panel detection, PAI's first status update, broker/discovery ACLs, the discovery prefix, and `paradox/interface/pai_status`. `paradox/interface/availability` only describes the MQTT connection; it does not prove the panel is connected.

**Next:** Follow the [safe zone test](./FAQ#safe-zone-test). If something is not working, see the [FAQ](./FAQ).
