# MQTT interface

PAI connects to an **external broker**. Examples use default topic names and YAML config.

## Connect

```yaml
MQTT_ENABLE: true
MQTT_HOST: 192.168.1.2
MQTT_PORT: 1883
MQTT_USERNAME: pai
MQTT_PASSWORD: 'replace-me'
```

| Optional setting | Default | Purpose |
|---|---|---|
| `MQTT_PROTOCOL` | `'3.1.1'` | Also supports `'3.1'` and `'5'`; quote the value |
| `MQTT_TRANSPORT` | `tcp` | Or `websockets` |
| `MQTT_QOS` | `0` | Publish QoS: 0, 1, or 2 |
| `MQTT_RETAIN` | `true` | Retain published state data |
| `MQTT_BASE_TOPIC` | `paradox` | Prefix for PAI topics |
| `MQTT_USE_NUMERIC_STATES` | `false` | Publishes booleans as `1`/`0` instead of `True`/`False` |

Keep `MQTT_USE_NUMERIC_STATES: false` with built-in Home Assistant discovery: its binary sensors and switches expect `True`/`False`.

For TLS, use the broker's TLS port and a CA file readable **inside PAI's runtime/container**:

```yaml
MQTT_PORT: 8883
MQTT_TLS_CERT_PATH: /etc/pai/certs/ca.crt
```

`localhost` means PAI's own host/container. For the Home Assistant Mosquitto add-on, use `core-mosquitto` only where that hostname is reachable.

## States and status

Topic names use sanitized element keys; inspect existing messages rather than guessing names.

| Topic | Content |
|---|---|
| `paradox/interface/availability` | MQTT connection availability: `online` / `offline` |
| `paradox/interface/pai_status` | PAI runtime status, e.g. `online`, `paused`, `initializing`, `error` |
| `paradox/states/partitions/<key>/<property>` | Partition states |
| `paradox/states/zones/<key>/<property>` | Zone states |
| `paradox/states/outputs/<key>/<property>` | Onboard or module PGM state, if available |
| `paradox/states/system/troubles/<property>` | Panel trouble states |
| `paradox/events/raw` | JSON live events when `MQTT_PUBLISH_RAW_EVENTS: true` (default) |
| `paradox/interface/command_status` | Command result text when `MQTT_PUBLISH_COMMAND_STATUS: true` |

Available properties vary by adapter and firmware:

| Element | Common properties |
|---|---|
| Partition | `current_state`, `target_state`, `arm`, `arm_stay`, `entry_delay`, `exit_delay`, `alarm` |
| Zone | `open`, `tamper`, `bypassed`, `alarm`, `rf_low_battery_trouble`, `signal_strength` |
| PGM | `on`, where supported |
| System | Voltage/battery measurements and trouble flags, where supported |

Status polling uses `KEEP_ALIVE_INTERVAL` (default 10 seconds); live events may update states sooner. Raw-event fields include `message`, `level`, `type`, `label`, `change`, and adapter-specific details. Inspect your panel's payloads; do not assume fixed character positions in event messages. For EVO panels, the payload also carries the numeric `major`, `minor` and `minor2` codes; their meaning is listed in [EVO event codes](./EVO-event-codes).

Raw events are also retained when `MQTT_RETAIN` is true. A new subscriber may receive the previous event; do not mistake that replay for a fresh alarm event.

`MQTT_PUBLISH_DEFINITIONS: true` additionally publishes definitions under `paradox/definitions/...`; it is not required for Home Assistant discovery.

## Commands

Publish commands **without retain**. PAI ignores messages delivered with the retained flag; retained control topics can still replay commands to other clients.

| Topic | Payloads / support |
|---|---|
| `paradox/control/partitions/<key>` | `arm`, `arm_stay`, `arm_force`, `disarm`; adapter-specific extras below |
| `paradox/control/zones/<key>` | `bypass`, `clear_bypass`; native EVO and MG/SP, not PRT3 |
| `paradox/control/outputs/<key>` | `on`, `off`, `on_override`, `off_override`; firmware/adapter-dependent |
| `paradox/control/utility_key/<number>` | PRT3 only; payload ignored; keys 1-251 |

Partition extras:

* MG/SP: `arm_sleep`, `arm_stay_stayd`, `arm_sleep_stay`, `disarm_all`.
* EVO: `arm_instant`, `beep_keypads`; no native `arm_sleep`.
* PRT3: `arm_away`, `arm_instant`, `arm_sleep` (maps to instant).

PGM extras: MG/SP supports `pulse`; EVO supports `release`. See [module PGMs](./Module-PGMs) for expansion outputs and optimistic state.

`<key>` can normally be an element key, numeric ID, or `all`. **Be careful with `all`**, especially output commands: onboard PGMs are selected before module PGMs, so it does not necessarily target both groups.

Without challenge mode, a partition/zone/output payload may include a username for logging, e.g. `arm JOHN`. This is **not authentication**.

### Spectra/Magellan bypass

The panel only offers a toggle. PAI checks cached `bypassed` state, skips an already-matching state, and refuses unknown state with a warning. Toggles are not automatically retried.

Wait for the new state before repeating a command. Simultaneous commands or keypad changes can race with the cache. EVO uses its own command behavior.

### Panic

EVO/PRT3 support depends on panel configuration and permissions. These commands can trigger real alarm reporting; do not use them for connectivity tests.

Topic shape: `paradox/panic/<fire|emergency|medical>/<partition-key>`. Payload: a loaded user key/ID. The runtime requires that user to exist even for PRT3, although PRT3's wire command does not carry a code. Coordinate any deliberate testing with the alarm installer/monitoring provider.

### Notifications

Publish message text to `paradox/notifications/<level>` to forward it to enabled text interfaces. Levels: `NOTSET`, `DEBUG`, `INFO`, `WARN`, `ERROR`, `CRITICAL`; each interface's minimum level still applies.

### Code toggle

`code_toggle-<code>` on a partition command topic toggles its armed state if the code exists in `MQTT_TOGGLE_CODES`:

```yaml
MQTT_TOGGLE_CODES:
  '123456755': 'Example reader'
```

Use string keys. This is a static token, not a rotating credential. Protect the topic and avoid retained commands.

`MQTT_TOGGLE_CODES` is not exposed by the stable Home Assistant add-on because its schema cannot represent arbitrary dictionary keys. Use a standalone configuration for this mapping.

## Access control and legacy challenge mode

Use broker authentication, ACLs, and TLS where appropriate. Anyone allowed to publish ordinary control commands can operate the panel.

The optional legacy challenge mode is **not a replacement for broker ACLs**:

```yaml
MQTT_CHALLENGE_SECRET: 'replace-with-a-long-secret'
MQTT_CHALLENGE_ROUNDS: 1000
```

It applies to basic partition, zone, output, door, and panic handlers, **not** PRT3 utility-key commands or notifications. The stable config loader accepts only a string secret; per-user dictionaries are not supported by the loader.

* Read the current challenge from `paradox/states/challenge`.
* Compute the response with the algorithm below and send `<command> <response>`.
* A validation attempt rotates the challenge, including a rejected attempt; do not reuse it.
* Ordinary Home Assistant/Homebridge controls cannot compute these responses and will stop working with challenge mode enabled.

```python
import hashlib

def response(challenge, secret, rounds=1000):
    digest = hashlib.sha1()
    text = (challenge + secret).encode()
    for _ in range(rounds):
        digest.update(text)
    return digest.hexdigest()
```

More setup: [Home Assistant](./Home-Assistant-integration), [Homebridge](./Homebridge), [OpenHAB](./OpenHAB).

**Next:** Choose one of those integrations, or follow the [safe zone test](./FAQ#safe-zone-test) in your MQTT client.
