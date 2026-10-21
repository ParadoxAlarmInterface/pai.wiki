# Installation

Choose one method. Run only one PAI instance against a panel connection.

| Method | Best for | Requirements |
|---|---|---|
| [Home Assistant add-on](./Home-Assistant) | Home Assistant OS with Supervisor | Add-on version/schema that supports your connection |
| [Docker / Compose](./Docker) | Standalone deployment, including Home Assistant Container/Core users | amd64, ARMv7, or ARM64 Linux host |
| [Manual / systemd](./Manual) | Python installations and Signal integration | Python 3.9+; service-user access to any serial device |

PAI **3.8.1** is available on [PyPI](https://pypi.org/project/paradox-alarm-interface/3.8.1/) and as `paradoxalarminterface/pai:3.8.1`.

## Before starting

* Check [compatibility](./Compatibility) and select a [connection](./Connection-methods).
* Obtain the required [credentials](./Configuration#pc-password).
* Set up an MQTT broker if using Home Assistant, Homebridge, OpenHAB, or MQTT directly.
* Back up your configuration before upgrading.

## After installation

1. Start PAI and confirm a successful panel connection in its logs.
2. Check broker connectivity and published states.
3. Configure your [integration](./Home#integrations-and-interfaces).

For configuration formats, file locations, and examples, see [Configuration](./Configuration).
