# Configuration

Choose a [connection](./Connection-methods), then enable the interfaces you need. Defaults below refer to **PAI 3.8.1**, not an add-on's prefilled options.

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
In 3.8.1, digit-only values become integers; other values remain strings. **Use a config file for booleans, lists, dictionaries, and codes with leading zeroes.** For example, `PAI_MQTT_ENABLE=true` is not converted to a Python boolean.

## PC password

For native serial and IP connections, `PASSWORD` is the panel's **PC communication password**, not the user/master/installer code or IP module password.

Find it in Babyware: **panel properties -> PC Communication (Babyware) -> PC Password**. It is normally four hexadecimal characters (`0-9`, `a-f`). Quote it to preserve leading zeroes:

```yaml
PASSWORD: '0000'  # Replace with the actual PC password
```

For IP150, also set `IP_CONNECTION_PASSWORD` to the module password. PRT3 instead uses `PRT3_USER_CODE` for arm/disarm; see [PRT3](./PRT3). MG6250 has a separate login protocol and [limited support](./Connection-methods#mg6250).

Repeated wrong-password attempts can lock out PC connections. Stop PAI and follow the panel's lockout/recovery procedure rather than retrying continuously. See [authentication troubleshooting](./FAQ#authentication-failed-wrong-password).

## Common settings

| Setting | 3.8.1 default | Purpose |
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

See the [released defaults](https://github.com/ParadoxAlarmInterface/pai/blob/3.8.1/paradox/config.py) for the complete reference. The [example config](https://github.com/ParadoxAlarmInterface/pai/blob/3.8.1/config/pai.conf.example) is a starting point, not an authoritative list of defaults.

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
