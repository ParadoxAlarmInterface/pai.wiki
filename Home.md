# Paradox Alarm Interface (PAI)

Connect a Paradox alarm panel to Home Assistant, Homebridge, OpenHAB, or another MQTT client.

Use the **latest stable release** for a new installation. This wiki follows released PAI; sections marked **development only** describe unreleased features and are not instructions for stable users. Check [latest release notes](https://github.com/ParadoxAlarmInterface/pai/releases/latest) before updating. Home Assistant add-on versions and available settings are managed separately.

## Start here

1. Find your **exact panel model and firmware**, and any IP/printer module model. Use the [panel setup table](./Compatibility#choose-your-panel) to find your path.
2. Choose one [connection method](./Connection-methods). Record the serial device/baud rate or IP address, and obtain the correct passwords.
3. Choose one [installation method](./Installation), then combine **one connection example** with the [minimal MQTT configuration](./Configuration#minimal-mqtt-configuration). Do not copy settings for other panel types.
4. Start PAI and confirm panel status in the logs. Set up [Home Assistant](./Home-Assistant-integration) or another interface below, then follow the [safe zone test](./FAQ#safe-zone-test). Test commands only when it is safe to operate the alarm.

### Quick start: Home Assistant OS + local IP + Mosquitto

If you have **HA OS/Supervisor**, a supported **MG/SP or EVO panel**, and an IP100/IP150-family module with working local PC access, follow the [end-to-end add-on quick start](./Home-Assistant#quick-start-ha-os--local-ip--mosquitto). It covers the broker login, add-on installation, minimal connection settings, and entity checks.

No compatible local IP module, or need expansion-module PGM/PRT3 utility-key discovery? Use the panel and installation choices above instead. This route is not for MG6250 or older Digiplex.

## Requirements

| Requirement | Notes |
|---|---|
| Panel | Spectra/Magellan or EVO; older Digiplex and MG6250 have [separate limitations](./Compatibility#choose-your-panel) |
| Connection | Native serial, IP100/IP150, serial over TCP, or a compatible PRT3 module |
| Credentials | PC password for native serial/IP; PRT3 uses a panel user code for disarming |
| Runtime | Python 3.11+ recommended for new manual installs, or a supported Docker host |
| MQTT broker | Required for MQTT integrations; not bundled with PAI |

## Integrations and interfaces

| Goal | Guide |
|---|---|
| MQTT states and commands | [MQTT interface](./MQTT-Interface) |
| Home Assistant discovery | [Integration](./Home-Assistant-integration) / [add-on installation](./Home-Assistant) |
| Apple HomeKit | [Homebridge](./Homebridge) |
| OpenHAB | [OpenHAB](./OpenHAB) |
| Notifications | [Pushover](./Pushover), [Pushbullet](./Pushbullet), [Signal and GSM](./Text-interfaces) |
| Notification selection | [Event filtering](./Event-filtering) |
| Temporary Babyware access through PAI | [IP interface](./IP-Interface) |
| PRT3 setup and limitations | [PRT3](./PRT3) |
| EVO expansion-module outputs | [Module PGMs](./Module-PGMs) |

## Upgrading

* Use a supported Python version; Python 3.11+ is recommended for new installations.
* Docker images no longer target ARMv6 or 32-bit x86.
* Home Assistant groups zone entities under individual zone devices. Check device-based automations after upgrading.
* Encrypted EVO serial is now supported for the full-AES protocol; firmware compatibility still matters.

Back up configuration, read the [latest release notes](https://github.com/ParadoxAlarmInterface/pai/releases/latest), and follow the update instructions for your installation method. Do not upgrade panel firmware solely to match a software example.

### MQTT Dash

The optional legacy dashboard requires `MQTT_DASH_PUBLISH: true`, a readable template at `MQTT_DASH_TEMPLATE`, and at least two loaded partitions. Subscribe the app to `metrics/exchange/pai` (or `MQTT_DASH_TOPIC`). It is not required for normal MQTT or Home Assistant use.

**Next:** [Choose your panel](./Compatibility#choose-your-panel).
