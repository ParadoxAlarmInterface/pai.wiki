# PRT3 ASCII connection

Available in the **latest stable PAI**. A compatible Paradox PRT3 printer module provides a documented ASCII serial interface, separate from native encrypted serial and IP150.

Check that your panel supports the PRT3 module. Connect its DB9 interface using a suitable **RS-232** adapter, not a bare TTL UART adapter. Match the module's configuration and baud rate.

## Minimal configuration

YAML example for a two-partition, 32-zone system:

```yaml
CONNECTION_TYPE: PRT3
PRT3_SERIAL_PORT: /dev/ttyUSB0
PRT3_SERIAL_BAUD: 9600
PRT3_USER_CODE: '1234'  # Replace with an authorized panel user code
PRT3_MAX_AREAS: 2
PRT3_MAX_ZONES: 32
PRT3_MAX_USERS: 32
```

Protect the config file: it contains a live disarm code. Do not share debug packet/message dumps containing codes.

**Next:** Choose an [installation method](./Installation) and combine these settings with the [MQTT configuration](./Configuration#minimal-mqtt-configuration).

| Setting | Stable default | Allowed / meaning |
|---|---|---|
| `PRT3_SERIAL_PORT` | `/dev/ttyUSB0` | Port visible to PAI |
| `PRT3_SERIAL_BAUD` | `9600` | `9600` or `19200`; match module settings |
| `PRT3_USER_CODE` | `''` | 1-6 digits; empty permits quick-arm only |
| `PRT3_MAX_AREAS` | `8` | 1-8; match programmed areas |
| `PRT3_MAX_ZONES` | `96` | 0-192; 0 disables zone polling |
| `PRT3_MAX_USERS` | `32` | 0-999; 0 skips user labels |
| `PRT3_COMM_TIMEOUT` | `10` | Initial `COMM&ok` timeout, 1-60 seconds |
| `PRT3_UTILITY_KEYS` | `{}` | Explicitly configured HA buttons |

Lower the counts to match your system: labels and status are requested serially, and large counts can delay startup/polling. The PC `PASSWORD` and `SERIAL_ENCRYPTED` settings are not used for PRT3.

## Supported features and limits

| Feature | Behavior |
|---|---|
| Status and labels | Areas, zones, users; polling plus live system events |
| Arm | Away, stay, force, instant; quick-arm requires One-Touch Arming on the panel |
| Disarm | Always requires `PRT3_USER_CODE`; the code must authorize the target area |
| HA alarm card | Away -> `arm`; home -> `arm_stay`; night -> `arm_sleep` (instant, not a distinct sleep mode) |
| HA state | Stay and instant both report `armed_home` |
| Utility keys | Panel-programmed actions; see below |
| Zone bypass / direct PGM control | Not supported |
| EEPROM definitions / panel time sync | Not supported; `SYNC_TIME` has no effect |
| Native IP150 proxy / Babyware | Not a PRT3 configuration interface |

## Utility key buttons

Only configured keys are discovered; numbers are 1-251. Program and verify the action on the panel first. This mapping is for standalone configurations: the stable Home Assistant add-on does not expose `PRT3_UTILITY_KEYS`, so it cannot configure these discovery buttons.

```yaml
PRT3_UTILITY_KEYS:
  1: 'Front gate'
  5: 'Garden lights'
MQTT_ENABLE: true
MQTT_HOMEASSISTANT_AUTODISCOVERY_ENABLE: true
```

Direct MQTT topic: `paradox/control/utility_key/1`. The payload is ignored. Send commands **without retain**.

Each publish triggers the action once; utility keys are not automatically retried because a second press could undo a toggle. Protect this topic with broker ACLs: the utility-key handler does **not** use MQTT challenge authentication, and `PRT3_UTILITY_KEYS` controls discovery, not which keys can be called.

The current stable **Home Assistant add-on** supports the PRT3 connection and scalar settings above, but not the utility-key discovery mapping. See [add-on setup and limitations](./Home-Assistant). For standalone setup, see [Docker](./Docker) or [Manual](./Manual).

Further details: [release-branch PRT3 guide](https://github.com/ParadoxAlarmInterface/pai/blob/master/docs/prt3-usage.md).

**Next:** Keep the PRT3 settings above and choose an [installation method](./Installation). If PAI is already installed, add them to your configuration and follow your installation guide to start it.
