# Configuration

Choose your [panel](./Compatibility#choose-your-panel) and [connection](./Connection-methods), then enable the interfaces you need. Defaults below refer to released standalone PAI, not an add-on's prefilled options. Development-only settings are kept in the relevant panel section.

## Minimal MQTT configuration

For Home Assistant, Homebridge, OpenHAB, or MQTT directly, add this to **one connection example** from [Connection methods](./Connection-methods) or [PRT3](./PRT3):

```yaml
MQTT_ENABLE: true
MQTT_HOST: 192.168.1.2  # Replace with your broker's reachable address
MQTT_PORT: 1883
MQTT_USERNAME: pai  # Replace with your broker login
MQTT_PASSWORD: 'replace-me'
MQTT_HOMEASSISTANT_AUTODISCOVERY_ENABLE: true  # Only needed for Home Assistant
```

These are YAML settings, not a complete `pai.conf`. Standalone YAML needs the `YAML` extra; in a Python `pai.conf`, use `=` and `True`/`False`. For the add-on, merge YAML into its Configuration tab. The broker is separate from PAI; use `core-mosquitto` for the HA Mosquitto add-on where reachable, not `localhost`.

Keep default limits initially (except for the [Digiplex limits](./Connection-methods#digiplex-development-only)). Once connected, configure [Home Assistant discovery](./Home-Assistant-integration) or your chosen interface, then follow the [safe zone test](./FAQ#safe-zone-test). Only test arm/disarm when safe; MQTT access can authorize real alarm commands.

## File formats and locations

| Format | Extensions | Example |
|---|---|---|
| Python | `.conf`, `.py` | `MQTT_ENABLE = True` |
| YAML | `.yaml` | `MQTT_ENABLE: true` |
| JSON | `.json` | `{"MQTT_ENABLE": true}` |

Do not mix formats. `.yml` is not accepted by the standalone config loader. YAML files require the `YAML` installation extra.

Configuration selection, in order:

1. `pai-service -c /path/to/pai.yaml`
2. `PAI_CONFIG_FILE=/path/to/pai.yaml`
3. First matching `pai.conf`, `pai.json`, or `pai.yaml` in: current directory, `~/.local/etc`, `/etc/pai`, `/usr/local/etc/pai`.

Python configs are executed: load only files you trust. Restrict config-file access to the service account and administrators; configs can contain panel codes and broker credentials.

### Environment overrides

Known settings can be overridden with a `PAI_` prefix, such as `PAI_MQTT_HOST=broker`.
Digit-only values become integers; other values remain strings. **Use a config file for booleans, lists, dictionaries, and codes with leading zeroes.** For example, `PAI_MQTT_ENABLE=true` is not converted to a Python boolean.

## PC password

For native serial and IP connections, `PASSWORD` is the panel's **PC communication password**, not the user/master/installer code or IP module password.

For EVO and MG/SP, find it in Babyware: **panel properties -> PC Communication (Babyware) -> PC Password**. It is normally four hexadecimal characters (`0-9`, `a-f`). Older Digiplex uses a four-digit PC password from its programming software/manual; MG6250 uses its own PC login. Quote passwords to preserve leading zeroes:

```yaml
PASSWORD: '0000'  # Replace with the actual PC password
```

For IP150, also set `IP_CONNECTION_PASSWORD` to the module password. PRT3 instead uses `PRT3_USER_CODE` for arm/disarm; see [PRT3](./PRT3). MG6250 has a separate login protocol and [limited support](./Connection-methods#mg6250).

Repeated wrong-password attempts can lock out PC connections. Stop PAI and follow the panel's lockout/recovery procedure rather than retrying continuously. See [authentication troubleshooting](./FAQ#authentication-failed-wrong-password).

## Common settings

| Setting | Stable default | Purpose |
|---|---|---|
| `CONNECTION_TYPE` | `Serial` | `Serial`, `IP`, or `PRT3` |
| `SERIAL_PORT` / `SERIAL_BAUD` | `/dev/ttyS1` / `9600` | Match the panel and adapter |
| `SERIAL_ENCRYPTED` | `false` | Full-AES EVO native serial; also applies to bare TCP tunnels |
| `KEEP_ALIVE_INTERVAL` | `10` | Seconds between status-update cycles |
| `IO_TIMEOUT` | `0.5` | I/O timeout in seconds |
| `LABEL_REFRESH_INTERVAL` | `900` | Seconds between label refreshes |
| `SYNC_TIME` | `false` | Panel time synchronization; unavailable through PRT3 |
| `SYNC_TIME_MIN_DRIFT` | `120` | Minimum drift in seconds; allowed minimum is 120 |
| `MQTT_ENABLE` | `false` | Enable MQTT |
| `MQTT_HOMEASSISTANT_AUTODISCOVERY_ENABLE` | `false` | Enable HA discovery |
| `LOGGING_LEVEL_CONSOLE` | `20` (`INFO`) | Console verbosity |
| `LOGGING_LEVEL_FILE` / `LOGGING_FILE` | `30` (`WARNING`) / `null` | File logging is disabled until a path is set |

See the [release-branch defaults](https://github.com/ParadoxAlarmInterface/pai/blob/master/paradox/config.py) for the complete reference. The [example config](https://github.com/ParadoxAlarmInterface/pai/blob/master/config/pai.conf.example) is a starting point, not an authoritative list of defaults. When diagnosing an older installation, select its release tag in GitHub; do not use `dev` defaults for a stable installation.

## Limits and performance

Limit the elements PAI loads and publishes:

```yaml
LIMITS:
  zone: '1-17,30-32,40'
  user: '1-6'
  door: ''
  pgm: '1-5'
  partition: 'auto'
  bus-module: ''
  key-switch: ''
```

* Numeric ranges are inclusive; an empty string selects none.
* `auto` leaves selection to the panel adapter; EVO can detect enabled zones and partitions.
* Element names vary by panel (`module`, `bus-module`, `repeater`, `keypad`, etc.). Use the names supported by your adapter.
* For PRT3, also reduce `PRT3_MAX_AREAS`, `PRT3_MAX_ZONES`, and `PRT3_MAX_USERS` to avoid polling unused elements.
* If supported by your panel, enable **Transmit zone status on serial port** in Babyware for prompt live events.
* Select a supported baud rate in both the panel and PAI. Do not change `IO_TIMEOUT` to mask a wrong baud rate.

Changing limits does not automatically remove old retained Home Assistant discovery messages. See [discovery cleanup](./Home-Assistant-integration#remove-unused-entities).

## Label encodings

```yaml
LABEL_ENCODING: paradox-en
```

Built-in choices: `paradox-ar`, `paradox-de`, `paradox-el`, `paradox-en`, `paradox-et`, `paradox-he`, `paradox-hu`, `paradox-pl`, `paradox-pt`, `paradox-ro`, `paradox-ru`, `paradox-tr`.

Standard [Python codec names](https://docs.python.org/3/library/codecs.html#standard-encodings), such as `cp936`, also work.

**Next:** Return to your installation guide to start PAI: [Home Assistant add-on](./Home-Assistant), [Docker](./Docker#plain), or [manual installation](./Manual#configure-and-run). Once it is connected, choose an [integration](./Home#integrations-and-interfaces).

## Home Assistant no-entry state mapping (available in not yet released 3.8.X)

`HOMEASSISTANT_ARM_NO_ENTRY_STATE` selects the Home Assistant armed state used to represent 
Paradox `arm_no_entry` arming state. This is the resulting state of an `arm_instant` command. 

Choose one of the standard
[Home Assistant armed states](https://www.home-assistant.io/integrations/alarm_control_panel/#alarm-control-panel-states):

| Value | Home Assistant meaning |
| --- | --- |
| `armed_home` | Protection while occupants are home |
| `armed_away` | Protection while occupants are away |
| `armed_night` | Night protection |
| `armed_vacation` | Protection during an extended absence |
| `armed_custom_bypass` | Protection with selected zones bypassed |

This changes only the reported state, not panel protection, commands or delays.
Other values are rejected when PAI loads the configuration.

The default is `armed_night` when the setting is omitted. It applies to all partitions, 
including when auto discovery is disabled.

For example, in `pai.conf`:

```python
HOMEASSISTANT_ARM_NO_ENTRY_STATE = 'armed_away'
```

The environment variable `PAI_HOMEASSISTANT_ARM_NO_ENTRY_STATE` overrides the
file setting. In Home Assistant add-on versions that expose this option, select
it from the configuration dropdown. Restart PAI after changing the setting.
