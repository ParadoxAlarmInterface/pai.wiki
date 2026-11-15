# OpenHAB

Example MQTT Things/Items for released PAI. Replace broker credentials and element keys; adapt syntax to your installed OpenHAB MQTT binding.

## PAI configuration

Enable and configure [MQTT](./MQTT-Interface). Keep `MQTT_USE_NUMERIC_STATES: false` for the `True`/`False` mappings below. The legacy challenge mode is not compatible with these plain commands.

## Things

`things/broker.things`:

```text
Bridge mqtt:broker:main "MQTT Broker" [ host="192.168.1.2", username="openhab", password="replace-me" ] {}
```

`things/paradox.things`:

```text
Thing mqtt:topic:paradox_pai "PAI" (mqtt:broker:main) {
    Channels:
        Type contact: online "PAI MQTT online" [
            stateTopic="paradox/interface/availability", on="online", off="offline"
        ]
        Type string: status "PAI runtime" [
            stateTopic="paradox/interface/pai_status"
        ]
}

Thing mqtt:topic:paradox_partitions_arm "Alarm partitions" (mqtt:broker:main) {
    Channels:
        Type switch: First_floor "First floor" [
            stateTopic="paradox/states/partitions/First_floor/arm", on="True", off="False"
        ]
}

Thing mqtt:topic:paradox_zones_open "Alarm zones" (mqtt:broker:main) {
    Channels:
        Type contact: Living_room "Living room" [
            stateTopic="paradox/states/zones/Living_room/open", on="True", off="False"
        ]
}
```

The availability topic describes MQTT connectivity, not panel health. Runtime `online` means normal operation; `paused`, `error`, etc. require attention.

## Items

`items/paradox.items`:

```text
Group gParadox "Alarm"
Group:Switch:OR(ON,OFF) gParadoxPartitions "Areas" <siren> (gParadox)
Group:Contact:OR(OPEN,CLOSED) gParadoxZones "Zones" <motion> (gParadox)

Contact Paradox_PAI_Online "PAI MQTT online [%s]" (gParadox) {
    channel="mqtt:topic:paradox_pai:online"
}
String Paradox_PAI_Status "PAI runtime [%s]" (gParadox) {
    channel="mqtt:topic:paradox_pai:status"
}
Switch Paradox_Partition_First_floor_Armed "First floor" <siren> (gParadoxPartitions) {
    channel="mqtt:topic:paradox_partitions_arm:First_floor",
    autoupdate="false"
}
Contact Paradox_Zone_Living_room "Living room [%s]" <door> (gParadoxZones) {
    channel="mqtt:topic:paradox_zones_open:Living_room"
}
```

Add further partitions/zones with their actual sanitized keys from MQTT Explorer.

## Command rule

`rules/paradox.rules`:

```text
rule "Arm/disarm partition"
when
    Member of gParadoxPartitions received command
then
    val value = if (receivedCommand == ON) "arm" else "disarm"
    val partition = transform("REGEX", "Paradox_Partition_(\\w+)_Armed", triggeringItem.name)
    val topic = "paradox/control/partitions/" + partition
    val actions = getActions("mqtt", "mqtt:broker:main")
    actions.publishMQTT(topic, value)
end
```

The rule assumes the item naming convention shown above and the OpenHAB REGEX transformation service is installed. Commands are non-retained. Protect control topics with broker ACLs.

## Sitemap example

```text
Frame label="Alarm" {
    Text item=Paradox_PAI_Status
    Switch item=Paradox_Partition_First_floor_Armed
    Text item=Paradox_Zone_Living_room
}
```

**Next:** Follow the [safe zone test](./FAQ#safe-zone-test). If something is not working, see the [FAQ](./FAQ).
