# Home Assistant add-on installation

The add-on requires **Home Assistant OS / Supervisor**. For Home Assistant Container/Core, run PAI separately with [Docker](./Docker) or [Python](./Manual), then use the same [MQTT integration](./Home-Assistant-integration).

## Version and supported settings

Install/update to the **latest stable add-on**, with `Serial`, `IP` and `PRT3` connections. Add-on releases and schemas are managed separately from PAI; check which core version your installed add-on ships. Supported architectures are **amd64, aarch64 and armv7**; `armhf` and `i386` are no longer included in the published image.

Check the [current add-on manifest](https://github.com/ParadoxAlarmInterface/hassio-repository/blob/master/paradox_alarm_interface_3.x/config.json) and your installed version. Update the repository information in the Add-on Store if the update is not yet listed.

| Setting / feature | Current stable add-on |
|---|---|
| PRT3 connection | Supported; use the `PRT3_*` settings |
| Full-AES EVO serial | `SERIAL_ENCRYPTED` is available; see [connection methods](./Connection-methods) |
| Module PGMs | Not configurable: `MODULE_PGM_ADDRESSES` requires integer keys, but add-on options are stored as JSON |
| PRT3 utility-key discovery / MQTT toggle-code mapping | `PRT3_UTILITY_KEYS` and `MQTT_TOGGLE_CODES` are not exposed; Supervisor schemas cannot represent arbitrary dictionary keys |
| Signal | Stock image lacks required D-Bus/Python dependencies |

For unsupported dictionary settings, use standalone [Docker](./Docker) or [Python](./Manual) with a native YAML/Python configuration file.

First [choose your panel](./Compatibility#choose-your-panel). Older Digiplex and expanded MG6250 features are **development only**, not available in the stable add-on. Use the [standalone development installation](./Installation#development-only) if you need them; it can publish to the same broker and HA MQTT integration.

## Quick start: HA OS + local IP + Mosquitto

Use this route for a supported **MG/SP (not MG6250) or EVO panel** and an IP100/IP150-family module whose firmware permits local PC access. Otherwise select [another connection](./Connection-methods). Do not enable `SERIAL_ENCRYPTED` or development `SERIAL_PROTOCOL` for this ordinary IP-module connection.

1. Install/configure an MQTT broker, such as the official Mosquitto broker add-on.
2. Create a dedicated broker login for PAI. Follow the [Mosquitto add-on instructions](https://github.com/home-assistant/addons/blob/master/mosquitto/DOCS.md).
3. Add this repository under **Settings -> Add-ons -> Add-on Store -> Repositories**:
   `https://github.com/ParadoxAlarmInterface/hassio-repository`
4. Install the stable **Paradox Alarm Interface** add-on.
5. While the add-on is stopped, merge the example below into its Configuration tab. Replace the panel IP address, both panel/module passwords, and broker login. Clear `IP_CONNECTION_SITEID` / `IP_CONNECTION_EMAIL` for local access and keep `IP_CONNECTION_BARE: false` (this is an IP module, not a TCP serial bridge).
6. Disconnect Babyware/other PC clients, start the add-on, and perform the checks below. Run only one PAI instance against this connection.

## Minimal local-IP example

Use YAML in the add-on Configuration tab:

```yaml
CONNECTION_TYPE: IP
IP_CONNECTION_HOST: 192.168.1.10
IP_CONNECTION_PORT: 10000
IP_CONNECTION_PASSWORD: 'paradox'  # Actual IP module password
PASSWORD: '0000'  # Actual PC password
MQTT_ENABLE: true
MQTT_HOST: core-mosquitto
MQTT_PORT: 1883
MQTT_USERNAME: pai
MQTT_PASSWORD: 'replace-me'
MQTT_HOMEASSISTANT_AUTODISCOVERY_ENABLE: true
```

Merge these settings into the existing options, and clear stale SWAN settings when selecting local IP. `127.0.0.1` is the add-on itself, not the Mosquitto add-on.

### Check the result

1. In the add-on logs, expect panel identification, successful authentication, and ongoing status updates without repeated disconnects. A broker connection alone does not prove the panel works.
2. Under **Settings -> Devices & services**, configure/confirm the MQTT integration uses the same Mosquitto broker. PAI should appear with an alarm entity for each loaded partition and zone entities under linked zone devices; exact entities depend on the panel.
3. When the alarm is disarmed, test a known non-24-hour door/contact and confirm its zone state changes in HA. Coordinate with your installer or monitoring provider first; do not test fire or other 24-hour zones this way. If entities are missing or unavailable, use the [discovery checklist](./Home-Assistant-integration#no-entities-or-unavailable-states); for authentication errors, stop repeated retries and use [the FAQ](./FAQ#authentication-failed-wrong-password).

Only test arm/disarm when safe, and never retain control messages. Repeated Home Assistant restarts are not normally necessary.

English field labels provide units, examples and warnings. Credential fields are masked, not encrypted; quote numeric-looking credentials to preserve leading zeros. Existing defaults and legacy validation are retained, so follow the documented PAI ranges even where the form accepts a broader value.

The second-instance add-on defaults to `MQTT_BASE_TOPIC: paradox2`. Keep each instance's base topic distinct.

### Serial connection

Instead of the IP connection settings, use:

```yaml
CONNECTION_TYPE: Serial
SERIAL_PORT: /dev/ttyUSB0
SERIAL_BAUD: 9600
PASSWORD: '0000'
```

Select the correct device under **Settings -> System -> Hardware -> All hardware**. Match the baud rate to the panel; see [connection methods](./Connection-methods).

### PRT3 connection

Use the [PRT3 minimal configuration](./PRT3#minimal-configuration) instead of native Serial/IP settings. Set `PRT3_SERIAL_BAUD` to exactly **9600 or 19200**, matching the DIP switches. Empty `PRT3_USER_CODE` permits quick-arm only; disarming requires an authorized 1-6 digit user code.

### Advanced settings and upgrades

The stable schema now exposes these settings in the Configuration tab:

| Area | Settings / guide |
|---|---|
| MQTT connection | `MQTT_TRANSPORT`, `MQTT_PROTOCOL`, `MQTT_QOS`, `MQTT_TLS_CERT_PATH`; see [MQTT setup](./MQTT-Interface#connect) |
| Home Assistant names | `MQTT_HOMEASSISTANT_ENTITY_PREFIX`, `MQTT_PREFIX_DEVICE_NAME`; see [entity naming](./Home-Assistant-integration#entity-naming) |
| Command results and authorization | `MQTT_PUBLISH_COMMAND_STATUS`, `MQTT_COMMAND_STATUS_TOPIC`, `MQTT_CHALLENGE_SECRET`, `MQTT_CHALLENGE_TOPIC`, `MQTT_CHALLENGE_ROUNDS`; challenge mode is incompatible with ordinary HA controls |
| Notifications | API URL/token and per-interface allow/ignore regex lists; see [event filtering](./Event-filtering) |
| Clock and outputs | `SYNC_TIME_TIMEZONE`, fractional `OUTPUT_PULSE_DURATION`; panel support still applies |
| Babyware listener | `IP_INTERFACE_BIND_ADDRESS`, `IP_INTERFACE_BIND_PORT`; container port mapping still applies |

* Merge changes into existing options rather than replacing your full configuration. Unused optional settings can remain unset.
* Use `MQTT_DEFINITION_TOPIC` (singular). The old `MQTT_DEFINITIONS_TOPIC` remains accepted for saved configurations but is ignored by PAI.
* Clear an interface's `*_EVENT_FILTERS` list before using its allow/ignore regex lists; the two filter modes cannot be combined.
* The add-on reads `/data/options.json`, not a `pai.conf` in Home Assistant's configuration directory. Editing options in YAML does not change their JSON storage format.
* The stock image overrides `LOGGING_FILE`, `MQTT_BIND_ADDRESS` and `MQTT_BIND_PORT` through environment variables.
* Babyware access is disabled by default. If enabled, restrict it to trusted clients and select a unique host port per instance; see [IP interface](./IP-Interface).

### Permission denied

Check that the add-on has access to the selected UART/USB device and that no other service is using it. On a standalone Linux/Docker deployment, grant access via the device group and mapping instead; see [Manual](./Manual#serial-permissions) and [Docker](./Docker).

Do not use world-writable serial devices (`chmod 666`) or permanent host-OS permission hacks. Home Assistant OS manages device access differently from a normal Linux installation.

**Next:** Start PAI and [check the result](#check-the-result), then see the [Home Assistant integration guide](./Home-Assistant-integration) for discovery and troubleshooting.
