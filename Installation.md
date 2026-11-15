# Installation

Choose one method and use its **latest stable** version. Run only one PAI instance against a panel connection. If you have not selected your panel yet, start with [Choose your panel](./Compatibility#choose-your-panel).

| Method | Best for | Requirements |
|---|---|---|
| [Home Assistant add-on](./Home-Assistant) | Home Assistant OS with Supervisor; [local-IP quick start](./Home-Assistant#quick-start-ha-os--local-ip--mosquitto) | Add-on version/schema that supports your connection; **no module PGM or PRT3 utility-key discovery mappings** |
| [Docker / Compose](./Docker) | Standalone deployment, including Home Assistant Container/Core users | amd64, ARMv7, or ARM64 Linux host |
| [Manual / systemd](./Manual) | Python installations and Signal integration | Python 3.11+ recommended; service-user access to any serial device |

Use the unpinned [PyPI package](https://pypi.org/project/paradox-alarm-interface/) or Docker `paradoxalarminterface/pai:latest`. Check [latest release notes](https://github.com/ParadoxAlarmInterface/pai/releases/latest); an add-on may ship a different version, so check its installed version/schema too.

Need EVO expansion-module PGMs or PRT3 utility-key discovery? Choose standalone Docker or Python with YAML/Python configuration, then use the same Home Assistant MQTT integration. PRT3 status and arm/disarm remain available through the stable add-on.

### Development only

The `dev` branch is **not the latest stable release**. Older Digiplex support and expanded MG6250 support currently require it. Use Docker `paradoxalarminterface/pai:dev` (see [Docker](./Docker)) or the [development source installation](./Manual#development-only). Do not add development-only settings to a stable installation. The stable Home Assistant add-on does not provide these features; use standalone PAI with the same MQTT broker instead.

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

**Next:** Follow your chosen installation guide: [Home Assistant add-on](./Home-Assistant), [Docker](./Docker), or [manual installation](./Manual).
