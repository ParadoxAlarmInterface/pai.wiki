# Compatibility

## Choose your panel

Start with the model printed on the panel, not just the keypad or IP module. PAI detects the native panel family; there is no `PANEL_TYPE` setting. **Older Digiplex DGP panels are not EVO panels**, and **MG6250 is not an ordinary MG/SP panel**.

| Your panel / interface | Setup path |
|---|---|
| Spectra SP / Magellan MG (except MG6250) | Latest stable; [serial](./Connection-methods#serial-connection), [local IP module](./Connection-methods#local-network-connection), or [bare TCP bridge](./Connection-methods#serial-over-ip-esp32). Usually 9600 baud for serial; match the panel. |
| EVO48 / EVO192 / EVOHD | Latest stable; the same native connections. Serial is typically 38400 or 57600; [full-AES encrypted serial](./Connection-methods#encrypted-evo-serial) needs an additional setting. IP150 does not use that serial setting. |
| Newer `+` models | Check the exact model/firmware in the reports below. Some use 115200 baud or require installer unlocking of the serial port; do not assume all `+` panels behave alike. |
| Compatible panel with a PRT3 module | Latest stable; follow [PRT3](./PRT3), using its RS-232 port and `PRT3_*` settings, not native serial settings. |
| DGP-48 / DGP-848 / DGP-NE96 (older Digiplex) | **Development only**; [Digiplex setup and limits](./Connection-methods#digiplex-development-only). Not supported by the current stable release. |
| MG6250 | Stable supports login only, not alarm integration. **Development only** adds partial monitoring/control; [MG6250 setup and limits](./Connection-methods#mg6250). |

**Next:** Choose a [connection method](./Connection-methods), then [how to install PAI](./Installation). Compatibility is model, firmware, and transport dependent; the reports below are evidence, not guarantees.

**Firmware caution:** EVO 7.50+ can encrypt native serial. The old blanket warning that encrypted serial cannot work is no longer correct, but not every encrypted format is supported. See [encrypted serial](./Connection-methods#encrypted-evo-serial). Firmware changes may be irreversible; do not upgrade solely to try PAI.

## Historical user reports

These reports span older PAI versions and are **not a certification matrix for the latest release**. A blank or `-` means unreported, not necessarily unsupported. Keep the reported module/version columns as supplied by contributors.

Other versions may work. When contributing a report, include the PAI version and leave unknown fields unreported.

| Panel | Panel firmware | IP100 firmware | IP150 firmware | IP150+ firmware | Local IP | SWAN | Serial | Notes |
|---|---|---|---|---|---|---|---|---|
| EVOHD | 4.50 | - | - |  | - | - | ❌ | Did not work with ESP32. #198 |
| EVOHD | 6.91 | - | 4.42 |  | ✅ | - | - |  |
| EVOHD | 7.30 | 4.42.002 | IP150 |  | ✅ | - | - |  |
| EVOHD | 7.31 | - | 1.34 |  | ✅ | - | - |  |
| EVOHD | 7.31 | 5.20.0E | - |  | ✅ | - | ✅ | Works with Serial via ESP32 |
| EVO48 | 2.20 | 5.10 | - |  | ✅ | - | - |  |
| EVO192 | 2.66 | 5.10.06 | - |  | ✅ | - | - |  |
| EVO192 | 3.20 | - | 5.3 |  | ✅ | - | - |  |
| EVO192 | 3.20.016 | - | - | 5.06.014 | ✅ | - | - |  |
| EVO192 | 6.86 | 5.10 | - |  | ✅ | - | - |  |
| EVO192 | 6.90 | 5.1.0 | 1.32 |  | ✅ | - | ✅ |  |
| EVO192 | 7.30 | - | 1.32 |  | ✅ | - | ✅ |  |
| EVO192 | 7.30 | - | 4.42 |  | ✅ | - | - |  |
| EVO192 | 7.31.1 | - | - | 5.02.019 | ✅ | - | - |  |
| EVO192 | 7.31 | - | - | 5.05 | ✅ | - | - |  |
| EVO192 | 7.52.1 | - | 1.34.000 |  | ✅ | - | - | #272 This panel FW has encrypted serial but connects fine via IP150 |
| EVO192 | 7.70.18 | - |  | 5.05.3 | ✅ | - | - | #272 This panel FW has encrypted serial but connects fine via IP150 |
| EVO192 | 7.70.1 | - |  | 5.06 | ✅ | - | - | #272 This panel FW has encrypted serial but connects fine via IP150 |
| MG5000 | 4.16.20 | - | 4.40 |  | ✅ | - | - |  |
| MG5000 | 4.72 | - | - | 5.6 | - | ✅ | - | Trying to work on local connection as well |
| MG5000 | 4.74.0 | - | - | - | - | - | ✅ | Connection through board serial pins with TTL-to-USB converter |
| MG5000 | 4.8.0 | - |  | 5.03 | ✅ | - | - |  |
| MG5050 | 4.77.001 | 1.52.001 | - |  | ✅ | - | - |  |
| MG5050 | 4.92 | - | - |  | ✅ | - | ✅ | Works with Serial via ESP8266 |
| MG5050 | 4.96 | - | 4.40 |  | ✅ | - | ✅ |  |
| MG5050 | 4.72 | - | 1.26 |  | ✅ | - | - |  |
| MG5050 | 4.74 | - | - |  | ✅ | - | ✅ | Works with Serial via ESP32 |
| MG5050 | 6.80 | - | 4.40 |  | ✅ | - | ✅ |  |
| MG5050 | 7.01.012 | - | 5.02.019 |  | ✅ | - | - |  |
| MG5050 | 7.01.012 | - | - | 5.06.030 | ✅ | - | - |  |
| MG5050 | 7.15.2 | - | 4.40.04 | - | ✅ | - | - |  |
| MG5050 | 7.15.2 | - | 5.02.042 | - | ✅ | - | - |  |
| MG5050 | 7.17.0 | - | - | - | ✅ | - | - | Works with Serial via ESP8266 |
| MG5050+ | 1.22.001 | - | - | ✅ | - | - | ✅ | Works with Serial via RPi Zero W - with baud rate set to 115200 |
| MG5050+ | 1.28.001 | - | - | - | - | - | ✅ | Works with Serial via ESP32 - with baud rate set to 115200. Required alternate 0-encoding for PC password [(see point 3 here)](https://github.com/ParadoxAlarmInterface/pai/wiki/FAQ#authentication-failed-wrong-password) |
| MG5050+ | 1.30 | - | - | - | - | - | ✅ | Works with Serial via ESP32 - with baud rate set to 115200. Required alternate 0-encoding for PC password [(see point 3 here)](https://github.com/ParadoxAlarmInterface/pai/wiki/FAQ#authentication-failed-wrong-password) |
| MG5075 | 1.3.8 | - | - |  | ✅ | - | ✅ |  |
| SP4000 | 5.20 | - | 5.02.019 |  | ✅ | - | ✅ |  |
| SP5500 | 2.40.1 | - | - |  | - | - | ✅ |  |
| SP5500 | 4.54 | - | 4.42 |  | ✅ | - | - |  |
| SP5500 | 4.94 | - | 5.02.45 | - | ✅ | - | - | Haven`t tested with Serial. Work on IP connection |
| SP5500 | 4.94 | - | - |  | ✅ | - | ✅ | Works with Serial via ESP32 |
| SP5500 | 6.10.2 | - | - |  | - | - | ✅ | USB to Serial via FTDI |
| SP5500 | 7.14.2 | - | - |  | ✅ | - | ✅ | USB to Serial via FTDI |
| SP5500 | 5.20 | - | 5.02.19 |  | ✅ | - | - | PAI 3.4.0 |
| SP6000 | 4.15 | - | - |  | - | - | ✅ |  |
| SP6000 | 4.54 | - | - | ✅ | ✅ | - | - |  |
| SP6000 | 4.72 | 1.24 | - | - | ✅ | - | - |  |
| SP6000 | 4.94 | - | - | 5.06.014 | - | - | ✅ |  |
| SP6000 | 6.80 | - | 5.02 |  | ✅ | ✅ | - | More stable with SWAN disabled |
| SP6000 | 7.00.012 | latest | - | - | ✅ | - | - | Works with IP100 module |
| SP6000 | 7.14.2 | - | 5.02.19 | - | ✅ | - | ✅ | Working with serial via ESP32 |
| SP6000+ | 1.15.5 | - | 5.2. | 5.3. | ✅ | - | - |  |
| SP6000+ | 1.23 b2 | - |  |  |  | - | ✅ | Need to unlock the serial port. Blue Eye Installer account |
| SP7000 | 5.18 | 5.20 | 1.39.02 |  | ✅ | - | - | Works with pai v3.7.0 |
| SP7000 | 5.20 | - | 4.40 |  | ✅ | - | - |  |
| SP7000 | 6.90 | - | 4.42 |  | ✅ | - | - |  |
| SP7000 | 7.14.2 | - | 5.2.9 |  | ✅ | ✅ | - |  |
| SP7000 | 7.14.2 | - | - | - | - | - | ✅ | Both USB to serial (FTDI) and serial via ESP32 |
| SP7000 | 7.14.2 | - | - | 5.5.8 | ✅ | - | - |  |
| SP7000+ | 1.15.005 | - | - | 5.06.014 | ✅ | - | - | Tested with "dev" branch |
| SP7000+ | 1.29.000 | - | - | 5.06.014 | ✅ | - | - | Tested with "dev" branch |
| SP7000 | 4.56 | - | - | 5.06 | ✅ | - | - | IP150+ on the LAN-only firmware (access code IP150PCN, see #356). PAI 3.8.1 |
| EVOHD+ | 1.3.1 | - | - | 5.06.014 | ✅ | - | - | Tested with "dev" branch |
| EVOHD+ | 1.4.1 | - | - | 5.06.014 | ✅ | - | - | Tested with "dev" branch |
| EVOHD+ | 1.09.010 | - | - | 5.06.016 | ✅ | - | - | Tested with v3.7.0 |

## MG6250 limitation

The current stable release provides authentication and session decryption, but not a complete MG6250 integration. Development adds partial features with provisional alarm decoding; see [MG6250](./Connection-methods#mg6250). Do not interpret a successful login as proof of reliable alarm monitoring.


***

#### Note:
For simpler table editing you can use https://www.tablesgenerator.com/markdown_tables

Copy only table to the editor. Not the whole page. Use Preview tab before submitting the change.

## Firmware-dependent features

Onboard PGM control on EVO192/EVOHD historically requires firmware 4.75+. Some panels still reject commands with error `0x1D`; improved diagnostics do not claim to resolve that rejection. [Module PGMs](./Module-PGMs) are a separate feature.

**Next:** Choose a [connection method](./Connection-methods).