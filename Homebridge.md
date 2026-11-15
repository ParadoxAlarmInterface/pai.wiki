# Homebridge / HomeKit

Use [MQTT-Thing](https://github.com/arachnetech/homebridge-mqttthing#readme) to connect PAI's MQTT topics to HomeKit. The examples are integration templates; replace names and credentials and check the plugin version's schema.

## Requirements
* MQTT Broker ([Mosquitto](https://mosquitto.org/) or other compatible)

## PAI Configuration
Enable and configure [MQTT](./MQTT-Interface). The following aliases are already the **released PAI defaults**; keep them if overriding `MQTT_COMMAND_ALIAS`.

Python (`pai.conf`):
```python
MQTT_COMMAND_ALIAS = {
    # For homebridge
    'armed_home': 'arm_stay',
    'armed_night': 'arm_sleep',
    'armed_away': 'arm',
    'disarmed': 'disarm'
}
```

## Homebridge configuration

1. Install [MQTT-Thing](https://github.com/arachnetech/homebridge-mqttthing#readme).
1. In Homebridge's `config.json` file, or through Homebridge's Config Editor, add the following accessory:
```json
{
            "accessory": "mqttthing",
            "type": "securitySystem",
            "name": "Pick a name",
            "url": "mqtt://<ip_address>",
            "username": "<username>",
            "password": "<password>",
            "topics": {
                "setTargetState": "paradox/control/partitions/PARTITION_NAME",
                "getTargetState": "paradox/states/partitions/PARTITION_NAME/target_state",
                "getCurrentState": "paradox/states/partitions/PARTITION_NAME/current_state"
            },
            "currentStateValues": [
                "armed_home",
                "armed_away",
                "armed_night",
                "disarmed",
                "triggered"
            ],
            "targetStateValues": [
                "armed_home",
                "armed_away",
                "armed_night",
                "disarmed"
            ],
            "restrictTargetState": [ 1, 3 ]
}
```
3. Finally, restart Homebridge.

- If you need home (index `0`) or night (index `2`), change `restrictTargetState` to include those indexes from `targetStateValues`.
- EVO panels do not support `armed_night` so remove index `2`: `"restrictTargetState": [ 0, 1, 3 ]`
- Through PRT3, night maps to instant arming and reports `armed_home`; it is not a distinct sleep state.
- You can lookup escaped partition names like `../partitions/PARTITION_NAME` in [MQTT Explorer](http://mqtt-explorer.com).
Unescaped `../partitions/PARTITION NAME` will not work.

### Motion sensors
Keep `MQTT_USE_NUMERIC_STATES = False` for the `True` / `False` payloads below.

1. In Homebridge's `config.json` file, or through Homebridge's Config Editor, add the following accessory:
```json
{
"accessory": "mqttthing",
"type": "motionSensor",
"name": "NAME-OF-ZONE",
"url": "mqtt://<ip_address>",
"username": "<username>",
"password": "<password>",
"topics": {
    "getMotionDetected": "paradox/states/zones/NAME-OF-ZONE/open"
},
    "onValue": "True",
    "offValue": "False"
}
```
2. Finally, restart Homebridge.

Use broker ACLs and trusted-network access. The legacy PAI MQTT challenge mode is not compatible with these ordinary commands.

**Next:** Follow the [safe zone test](./FAQ#safe-zone-test). If something is not working, see the [FAQ](./FAQ).
