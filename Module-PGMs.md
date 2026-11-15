# EVO expansion-module PGMs

Released PAI can control PGMs on EVO Combus expansion modules. These are separate from the panel's onboard PGMs.

## Configure

Use the module address shown in Babyware, not its serial number. Each entry maps an **integer module address (1-254)** to its **output count (1-4)**:

```yaml
MODULE_PGM_ADDRESSES:
  4: 4
  7: 1
MQTT_ENABLE: true
MQTT_HOMEASSISTANT_AUTODISCOVERY_ENABLE: true
```

Python equivalent for `pai.conf`:

```python
MODULE_PGM_ADDRESSES = {4: 4, 7: 1}
```

Use YAML or Python, not JSON, for this mapping: JSON object keys become strings and are rejected as module addresses by stable PAI. Development uses a different format; do not copy `dev` examples into a stable installation.

The stable Home Assistant add-on does **not** expose this setting. Its YAML editor still saves options as JSON, so it cannot preserve integer keys. Use a standalone Docker/Python installation with a native configuration file for module PGMs.

## Control and states

| Example | Topic / payload |
|---|---|
| Force module 4 output 1 on | `paradox/control/outputs/module4_pgm1` / `on_override` |
| Force it off | Same topic / `off_override` |
| Return control to panel programming | Same topic / `release` |
| Published state | `paradox/states/outputs/module4_pgm1/on` |

Other protocol actions include `on` and `off`; use override commands when a forced state is required. Publish commands **without retain**.

Home Assistant discovers a switch per configured output, using `on_override` and `off_override`.

## Limits

* State is **optimistic**: no RAM status block is available. `on` starts as `False`, then reflects accepted commands, not independent hardware feedback.
* Panel programming or external changes may differ from the cached state; `release` does not provide a fresh physical-state reading.
* Do not treat a PGM state as confirmation that a connected device operated.
* Support is specific to EVO; it does not add module control to PRT3 or MG6250.

See [MQTT](./MQTT-Interface) for topic customization and access control.
