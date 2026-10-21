# Paradox Alarm Interface (PAI)

Connect a Paradox alarm panel to Home Assistant, Homebridge, OpenHAB, or another MQTT client.

This guide describes **PAI 3.8.1**. Home Assistant add-on versions and available settings are managed separately.

## Start here

1. Check [panel compatibility](./Compatibility).
2. Choose a [connection method](./Connection-methods).
3. [Install PAI](./Installation) and [configure it](./Configuration).
4. Connect [Home Assistant](./Home-Assistant-integration) or another interface below.

## Requirements

| Requirement | Notes |
|---|---|
| Panel | Spectra/Magellan or EVO; MG6250 has login-only support |
| Connection | Native serial, IP100/IP150, serial over TCP, or a compatible PRT3 module |
| Credentials | PC password for native serial/IP; PRT3 uses a panel user code for disarming |
| Runtime | Python 3.9+ for manual installs, or a supported Docker host |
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

## Upgrading to 3.8.x

* Python 3.8 and older are no longer supported.
* Docker images no longer target ARMv6 or 32-bit x86.
* Home Assistant groups zone entities under individual zone devices. Check device-based automations after upgrading.
* Encrypted EVO serial is now supported for the full-AES protocol; firmware compatibility still matters.

See [release notes](https://github.com/ParadoxAlarmInterface/pai/releases/tag/3.8.1) and [troubleshooting](./FAQ). Do not upgrade panel firmware solely to match a software example.

### MQTT Dash

The optional legacy dashboard requires `MQTT_DASH_PUBLISH: true`, a readable template at `MQTT_DASH_TEMPLATE`, and at least two loaded partitions. Subscribe the app to `metrics/exchange/pai` (or `MQTT_DASH_TOPIC`). It is not required for normal MQTT or Home Assistant use.
