# Connection methods

First [choose your panel](./Compatibility#choose-your-panel). Select **one** connection below and add the [MQTT settings](./Configuration#minimal-mqtt-configuration) if needed. `CONNECTION_TYPE` selects the transport, not the panel family; PAI detects the family.

| Connection | `CONNECTION_TYPE` | Notes |
|---|---|---|
| [Native serial](#serial-connection) | `Serial` | USB serial adapter / supported panel interface |
| [IP100 / IP150](#ip-module-connection-ip100-ip150) | `IP` | Prefer a local connection |
| [Serial over TCP](#serial-over-ip-esp32) | `IP` + `IP_CONNECTION_BARE: true` | Transparent serial bridge, not an IP150 |
| [PRT3](./PRT3) | `PRT3` | ASCII printer-module interface; different features and credentials |

These examples use **YAML**. For `pai.conf`, use Python syntax (`=` and `True`/`False`); see [Configuration](./Configuration).

## Serial connection

The panel serial port must be available. Use a suitable USB serial adapter or a level-shifted interface that matches your hardware. Follow the panel/adapter manuals; pin order and voltage levels are not universal.

**Do not connect the panel's AUX+ to a serial data input or directly to a Raspberry Pi/ESP32 supply. Do not connect 5 V signals directly to a 3.3 V-only GPIO.** Use appropriate isolation/level conversion and a qualified installer if unsure.

```yaml
CONNECTION_TYPE: Serial
SERIAL_PORT: /dev/serial/by-id/your-adapter
SERIAL_BAUD: 9600
PASSWORD: '0000'  # Replace with the PC password
```

| Panel | Typical baud rate | Notes |
|---|---|---|
| Spectra / Magellan | 9600 | Match the actual panel setting |
| EVO | 38400 or 57600 | Both ends must match |
| Newer `+` panels | May use 115200 | Check the model manual and compatibility reports |
| MG6250 | 57600 | Login-only support; see below |
| Older Digiplex DGP | 19200 on the tested DGP-848 | Development only; match your panel, see [Digiplex](#digiplex-development-only) |

On Home Assistant OS, inspect **Settings -> System -> Hardware -> All hardware** for the adapter. On standalone Linux, check [serial permissions](./Manual#serial-permissions). Docker must map the device into the container.

### Encrypted EVO serial

The latest stable release supports the **full-AES** serial protocol used by supported EVO firmware 7.50+:

```yaml
SERIAL_ENCRYPTED: true
PASSWORD: '0000'  # Actual PC password; preserve leading zeroes
```

This also applies to [bare serial-over-TCP](#serial-over-ip-esp32). Leave it disabled for unencrypted serial and for ordinary IP100/IP150 module connections. The compact Babyware `E0 FE` format is different and is not decrypted by this stable feature. Development has a separate `SERIAL_PROTOCOL` option; it is not a stable setting.

Do not upgrade firmware solely to enable encryption: firmware changes may be irreversible, and support is protocol/model-specific. See [compatibility](./Compatibility) and the [release-branch protocol notes](https://github.com/ParadoxAlarmInterface/pai/blob/master/docs/serial_encryption.md).

### MG6250

**Stable: authentication and session decryption only.** A stable installation cannot monitor or control MG6250; a successful login is not a complete integration.

**Development only:** [install `dev`](./Installation#development-only) for partial labels, status, events, partition arm/stay/sleep/disarm, zone bypass/definition, output control, and time synchronization. Alarm bits are provisional, and other controls remain unsupported. Do not rely on this experimental integration as your sole alarm-reporting channel.

Status and alarm decoding are capture-derived: validate them on your own hardware. **Live event reception and PGM state reporting are not implemented.** Pulse cleanup is best effort; verify the actual output state after a disconnect.

Use the MG6250 PC communication username and nonempty password (not a keypad code):

```yaml
CONNECTION_TYPE: Serial
SERIAL_PORT: /dev/ttyUSB0
SERIAL_BAUD: 57600
MG6250_USERNAME: admin
PASSWORD: 'your-PC-password'
```

MG6250 uses its own encrypted protocol. Do not enable `SERIAL_ENCRYPTED` for it; that option selects EVO framing.

On development only, the optional `MG6250_SESSION_FILE` can persist the session key so PAI can resume a busy session after restart. The current stable Home Assistant add-on does not expose this setting; use standalone PAI.

For the [Docker setup](./Docker), create a private host directory writable by the configured container user:

```bash
mkdir -p ~/docker/pai/state
chmod 700 ~/docker/pai/state
```

Add `./state:/var/lib/pai` to the Compose service's `volumes` (or `-v "$HOME/docker/pai/state:/var/lib/pai"` to `docker run`). Make sure the configured container user owns the host directory, then add to `pai.yaml`:

```yaml
MG6250_SESSION_FILE: /var/lib/pai/mg6250-session.json
```

The file resides on the host at `~/docker/pai/state/mg6250-session.json`. For manual installations, instead choose an existing private, persistent directory writable by the PAI user and use its absolute path. The file **remains after logout and contains the secret session key**. PAI logs a warning if it cannot save the file; session recovery will not be available. The Docker config mount `/etc/pai` is read-only and cannot store it. See the [development driver](https://github.com/ParadoxAlarmInterface/pai/blob/dev/paradox/hardware/mg6250/panel.py) for current coverage.

### Digiplex (development only)

Older **DGP-48 / DGP-848 / DGP-NE96** panels require the [development installation](./Installation#development-only). The reference installation is DGP-848 firmware A095, with an ESPHome serial-to-TCP bridge at **19200 baud, 8N1**. Other models/connections are not equivalently verified.

For a direct serial adapter:

```yaml
CONNECTION_TYPE: Serial
SERIAL_PORT: /dev/ttyUSB0
SERIAL_BAUD: 19200  # Match the panel; tested DGP-848 rate
PASSWORD: '1234'  # Replace with the four-digit PC password, not an installer code
LIMITS:
  zone: '1-26'  # Replace with the zones actually installed (within 1-48)
  partition: '1-2'  # Only partitions 1-2 are implemented
DIGIPLEX_PARTITION_NAMES:
  1: House
  2: Garage
```

The optional partition-name mapping supplies labels only. For a TCP bridge, use the [bare TCP connection block](#serial-over-ip-esp32) instead of `CONNECTION_TYPE`, `SERIAL_PORT`, and `SERIAL_BAUD` above; keep the password, limits, and optional names. Set the bridge UART to 19200. Leave `SERIAL_ENCRYPTED` disabled; there is no `CONNECTION_TYPE: Digiplex`.

* Only **zones 1-48 and partitions 1-2** are implemented, including on DGP-848/NE96. Zone existence is not detected; set `LIMITS` to avoid publishing unused zones.
* Status and tamper are polled; zone labels and partition arm/disarm are supported. There is **no event history, PGM/siren control, zone control, or panic**.
* Notifications need status-change filters (for example `change,alarm`), not only `live` filters. See [event filtering](./Event-filtering).
* PC arming uses the panel's auto-arm exit delay. Instant arm is reported as full arm; HA night maps to stay. Test modes safely before relying on automations.
* After a broken connection, the panel needs about **30 seconds of complete line silence** to release a stale session. Stop other clients; repeated requests prolong the problem.
* HA device identity depends on the connection address/path; changing it can create a new device.

See the [development Digiplex driver notes](https://github.com/ParadoxAlarmInterface/pai/blob/dev/paradox/hardware/digiplex/README.md) for tested coverage and limitations. These settings do not apply to EVO or the stable add-on.

<a id="ip-module-connection-IP100-IP150"></a>
## IP module connection (IP100, IP150)

PAI implements the reverse-engineered PC connection protocol. IP100, IP150, IP150+, and IP150S compatibility depends on module firmware; check [user reports](./Compatibility).

| IP150 firmware | Historically supported connection |
|---|---|
| Below 4.x | Local |
| 4.x to below 4.40.004 | SWAN only |
| 4.40.004 and newer | Local and SWAN, subject to model/firmware restrictions |

These are historical ranges, not a guarantee for every future firmware. Check reports before changing firmware.

### Local network connection

```yaml
CONNECTION_TYPE: IP
IP_CONNECTION_HOST: 192.168.1.10
IP_CONNECTION_PORT: 10000
IP_CONNECTION_PASSWORD: 'paradox'  # Actual module password
IP_CONNECTION_SITEID: null
IP_CONNECTION_EMAIL: null
PASSWORD: '0000'  # Actual panel PC password
```

* Clear `IP_CONNECTION_SITEID` and `IP_CONNECTION_EMAIL` to avoid selecting SWAN.
* IP modules generally allow one PC session at a time. Disconnect Babyware/other clients before starting PAI; concurrent Insite Gold access may also be affected.
* Keep the module on a trusted network. Do not expose its port to the internet.

### Cloud connection (SWAN) - not recommended

Prefer local IP or serial. SWAN adds cloud dependence and reconnection problems; also see the [published security concerns](https://github.com/CriticalSecurity/paradox).

```yaml
CONNECTION_TYPE: IP
IP_CONNECTION_SITEID: 'your-site-id'
IP_CONNECTION_EMAIL: 'you@example.com'
IP_CONNECTION_PANEL_SERIAL: null  # First panel; set a serial to select another
IP_CONNECTION_PASSWORD: 'paradox'  # Actual module password
PASSWORD: '0000'  # Actual PC password
```

The local host/port are not used for a SWAN connection. Avoid repeated login attempts with incorrect credentials.

## Serial over IP (ESP32)

A transparent TCP bridge forwards the **native serial byte stream**, without an IP150 wrapper:

```yaml
CONNECTION_TYPE: IP
IP_CONNECTION_HOST: 192.168.1.20
IP_CONNECTION_PORT: 23  # Use the bridge's configured port
IP_CONNECTION_BARE: true
IP_CONNECTION_SITEID: null
IP_CONNECTION_EMAIL: null
PASSWORD: '0000'
```

Set the bridge's UART baud rate to match the panel; `SERIAL_BAUD` does not configure a remote bridge. `IP_CONNECTION_PASSWORD` is not used to authenticate a bare TCP tunnel.

For full-AES EVO serial, also set `SERIAL_ENCRYPTED: true`. A tunnel does not bypass firmware encryption.

Restrict the bridge to a trusted network/VPN. Bare TCP has no IP150 authentication or network TLS.

Community bridge projects (separate from PAI):

* [PAI-ESP32 / ESPHome examples](https://github.com/cybertza/PAI-ESP32)
* [ESP8266 example discussion](https://github.com/ParadoxAlarmInterface/pai/issues/198#issuecomment-771388699)

Review hardware-level safety and firmware instructions in those projects; PAI tests do not validate their wiring or firmware.

## Ethernet-USB-Interface

The community [Paradox Ethernet-USB Interface](https://github.com/dmylnka/Paradox-Ethernet-USB-Interface) provides a serial bridge over USB or Ethernet.

Use the [serial configuration](#serial-connection) for USB, or [bare TCP configuration](#serial-over-ip-esp32) for Ethernet. This is not an IP150 module. Use the actual device path/host/port and the configuration syntax appropriate to your file.

**Next:** Choose an [installation method](./Installation). Keep your chosen connection settings handy; you will combine them with MQTT settings during installation.
