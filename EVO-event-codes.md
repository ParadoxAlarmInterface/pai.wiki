This page lists what each Paradox EVO (EVO192, EVO48) event code means, with the name BabyWare shows for it. Use it to write automations on the raw event (`paradox/events/raw`, see [[MQTT Interface|MQTT-Interface]] and [[Home Assistant integration|Home-Assistant-integration]]) by number instead of by text.

PAI publishes each live event's properties as JSON. For EVO panels these include the numbers `major`, `minor` and `minor2`, next to `type`, `label`, `message`, `level` and `change`. Inspect a few of your own payloads first; trigger on the numbers, not on the English message text.

- An event is a pair: **major** = event group (0–67), **minor** = sub-code. Some events also carry a second sub-code (minor2): user number, module address or module type.
- `38/18` = major 38, minor 18. `z` = the minor is a zone number, `u` = a user number.
- **Confidence**
  - **Seen** – code and BabyWare name matched in a real BabyWare event database: 7,610 events of an EVO192 (fw 7.80.003) with IP150 and RTX3.
  - **Two sources** – BabyWare's language file and the panel's default keypad texts give the same code; not seen live.
  - **Code table** – the TM50 touch keypad's firmware (EVO, v2.03) lists the event texts in code order. The table agrees with every code marked Seen; names in quotes are translated from its Hungarian text where BabyWare has no name.

## Event groups (major)

| Major | Minor | BabyWare name | Meaning | Confidence |
| --- | --- | --- | --- | --- |
| 0 | z | Zone OK | Zone closed | Two sources |
| 1 | z | Zone Opened | Zone opened | Two sources |
| 2 | z | Zone Tampered | Zone tamper | Two sources |
| 3 | z | Zone Fire Loop | Fire loop trouble on a zone | Two sources |
| 4 | see below | (non-reportable events) | Arming modes, Midnight, software access, entry delay | Seen |
| 5 | u | User Code Entered | A code was typed on a keypad | Seen |
| 6 | u | Access Granted to User | Access control: door opened by a user | Two sources |
| 7 | u | Bypass Access by User | Bypass menu entered | Seen |
| 8 | z | Transmission delay on zone in alarm | Alarm with transmission delay | Two sources |
| 9 | u | Arm with Master code | Armed by a master code | Seen |
| 10 | u | Arm with User Code # | Armed by a user code | Seen |
| 11 | keyswitch | Arm with Keyswitch | Armed by a keyswitch | Two sources |
| 12 | see below | (special arming) | Auto-arm, PC arm, late to arm, partial | Seen |
| 13 | u | Disarm with Master Code | Disarmed by a master code | Seen |
| 14 | u | Disarm with User Code # | Disarmed by a user code | Seen |
| 15 | keyswitch | Disarm with Keyswitch | Disarmed by a keyswitch | Two sources |
| 16 | u | Disarm after Alarm with Master Code | Disarmed in alarm, master code | Seen |
| 17 | u | Disarm after Alarm with User code # | Disarmed in alarm, user code | Seen |
| 18 | keyswitch | Disarm after Alarm with Keyswitch | Disarmed in alarm, keyswitch | Two sources |
| 19 | u | Cancel Alarm with Master | Alarm cancelled, master code | Seen |
| 20 | u | Cancel Alarm with User Code # | Alarm cancelled, user code | Seen |
| 21 | keyswitch | Cancel Alarm with Keyswitch | Alarm cancelled, keyswitch | Two sources |
| 22 | see below | (special disarming) | Auto-arm cancelled, PC disarm | Seen |
| 23 | z | Zone Bypassed on arming | Zone bypassed when arming | Seen |
| 24 | z | Zone in Alarm | **Burglary alarm** | Seen |
| 25 | z | Fire Alarm | **Fire alarm** | Two sources |
| 26 | z | Zone Restore Alarm | Zone normal after alarm | Seen |
| 27 | z | Fire Alarm Restore | Fire zone normal | Two sources |
| 28 | u | Early to Open by User | Disarmed earlier than scheduled | Two sources |
| 29 | u | Late to Open by User | Disarmed later than scheduled | Two sources |
| 30 | see below | (special alarm) | **Panic**, police code | Seen |
| 31 | u | Duress Alarm by User | **Duress code** entered | Two sources |
| 32 | z | Zone # shutdown | Zone shut down after repeated alarms | Two sources |
| 33 | z | Zone Tampered | Zone tamper (reported) | Two sources |
| 34 | z | Zone Tamper Restored | Tamper cleared | Two sources |
| 35 | see below | (special tamper) | Keypad / voice / software lockout | Seen |
| 36 | see below | Trouble: … | **System trouble** started | Seen |
| 37 | see below | Trouble restore: … | System trouble cleared | Seen |
| 38 | see below | Trouble: … (module) | **Module trouble** started | Seen |
| 39 | see below | Trouble restore: … (module) | Module trouble cleared | Seen |
| 40 | phone # | Fail to communicate on tel # | Report to the monitoring station failed | Two sources |
| 41 | z | Trouble: Low Battery on wireless zone | **Low battery** in a wireless detector | Seen |
| 42 | z | Trouble: Wireless zone missing | Wireless detector not heard | Two sources |
| 43 | z | Trouble restore: Low Battery on wireless zone | Battery replaced | Seen |
| 44 | z | Trouble restore: Wireless zone missing | Detector heard again | Two sources |
| 45 | see below | (special events) | Cold/warm start, software access, installer | Seen |
| 46 | u | Early to Close by User | Armed earlier than scheduled | Two sources |
| 47 | u | Late to Close by User | Armed later than scheduled | Two sources |
| 48 | key | Utility Key Pressed | Keypad utility key | Two sources |
| 49 | door | Request for exit on door | Request to exit | Two sources |
| 50 | door | Access Denied on Door | Access denied | Two sources |
| 51 | door | Door Left Open Alarm | Door held open | Two sources |
| 52 | door | Door Forced Alarm | Door forced | Two sources |
| 53 | door | Door Left Open Restore | Door closed again | Two sources |
| 54 | door | Door Forced Restore | Forced door closed again | Two sources |
| 55 | z | Intellizone Triggered | First trip of an Intellizone | Seen |
| 56 | z | Zone Excluded On Force Arming | Open zone left out when force-armed | Seen |
| 57 | z | "Zone back in arm status" | A zone left out by force arming closed and is armed again | Code table |
| 58 | module | "New module added" | Module added on the bus | Code table |
| 59 | module | "Module removed" | Module removed from the bus | Code table |

## Sub-codes

### Major 4 – non-reportable events

| Code | BabyWare name | Meaning | Confidence |
| --- | --- | --- | --- |
| 4/0 | Telephone Line Monitoring Trouble | Phone line trouble | Two sources |
| 4/1 | Sensor Reset | Smoke / sensor power reset | Seen |
| 4/2 | Instant Arming | Armed without entry delay | Seen |
| 4/3 | Stay Arming | Armed in Stay mode | Seen |
| 4/4 | Force Arming | Force-armed (BabyWare's internal key: AwayArming) | Seen |
| 4/5 | Stay To Full Arm | Stay switched to full arming | Two sources |
| 4/6 | Voice Access | Voice module menu used | Two sources |
| 4/7 | Remote Access | Remote control access (minor2 = user) | Two sources |
| 4/8 | PC Fail To Communicate | Software connection failed | Two sources |
| 4/9 | Midnight | Daily marker at 00:00 | Seen |
| 4/10 | EVO Access | Software session started | Seen |
| 4/11 | EVO Access Finished | Software session ended | Seen |
| 4/12 | Call Babyware | Panel called the software | Two sources |
| 4/13 | Force the panel to answer the incoming call | Forced answer | Seen |
| 4/14 | Cancel Communication | Communication cancelled | Two sources |
| 4/15 | "Reset to factory defaults" | Panel reset to factory defaults | Code table |
| 4/16 | "Aux output on by hand" | AUX output switched on manually | Code table |
| 4/17 | "Aux output off by hand" | AUX output switched off manually | Code table |
| 4/18 | "Voice report failed" | Voice reporting failed | Code table |
| 4/19 | "Communication restored" | Reporting works again | Code table |
| 4/20 | minor2 6: End User Software Access through IP Module · minor2 9: Software Access - IP Module - Webpage · minor2 2: Software access through IP Module | Login through the IP150 | Seen |
| 4/21–24 | "Receiver 1–4 registration" | IP receiver registration | Code table |
| 4/32 | "Sleep Arming" | Armed in Sleep mode | Code table |
| 4/33 | "Sleep To Full Arm" | Sleep switched to full arming | Code table |
| 4/34 | "Arming with trouble" | Armed while a trouble was present | Code table |
| 4/35 | "Installer access started" | Installer access right started | Code table |
| 4/36 | "Installer access finished" | Installer access right ended | Code table |
| 4/37 | "Exit delay started" | Exit delay started (the Hungarian text says "disarm delay") | Code table |
| 4/39 | Entry delay start on area by zone | **Entry delay started** | Seen |
| 4/40 | "One-touch key (no code)" | One-touch key used | Code table |

### Major 12 – special arming / major 22 – special disarming

| Code | BabyWare name | Meaning | Confidence |
| --- | --- | --- | --- |
| 12/0 | Auto-Arm on No Movement or On Time | Panel armed itself | Seen |
| 12/1 | PC Arm | Armed from software (BabyWare, IP150, PAI) | Seen |
| 12/2 | System was not armed at the time programmed (Late to arm) | Scheduled arming missed | Seen |
| 12/3 | No activity in the system | No-movement arming | Two sources |
| 12/4 | Partial Arming | Armed with zones bypassed | Seen |
| 12/5 | System armed with a superkey | One-touch arming | Two sources |
| 12/8 | System armed by voice module | Armed by phone | Two sources |
| 12/9 | "Missed closing" | Closing missed | Code table |
| 12/10 | "Full arming by app" | Armed from the app | Code table |
| 12/11 | "Stay arming by app" | Stay-armed from the app | Code table |
| 12/12 | "Force arming by app" | Force-armed from the app | Code table |
| 12/13 | "Instant arming by app" | Instant-armed from the app | Code table |
| 22/0 | Auto Arm Canceled | Scheduled arming cancelled | Seen |
| 22/1 | Disarmed with Super Key | One-touch disarming | Two sources |
| 22/2 | PC Disarm | Disarmed from software | Seen |
| 22/3 | Disarmed After alarm with software | Disarmed from software in alarm | Seen |
| 22/4 | Cancel Alarm with software | Alarm cancelled from software | Seen |
| 22/8 | System disarmed by voice module | Disarmed by phone | Two sources |

### Major 30 – special alarms (minor2 = user)

| Code | BabyWare name | Meaning | Confidence |
| --- | --- | --- | --- |
| 30/0 | Panic Emergency | **Emergency panic** (some translations wrongly say "medical") | Seen |
| 30/1 | Panic Medical | **Medical panic** (keys 4 + 6) | Seen |
| 30/2 | Panic Fire | **Fire panic** | Seen |
| 30/3 | Recent Closing | Alarm shortly after arming | Code table |
| 30/4 | Police Code | Police code entered | Code table |
| 30/5 | Global Shutdown | Global zone shutdown | Code table |
| 30/6 | "Exit error by user" | Exit error | Code table |
| 30/8 | "Telephone line alarm" | Phone line trouble alarm | Code table |
| 30/9 | "Communication failure alarm" | Report to the monitoring station failed | Code table |
| 30/10 | "Module tamper alarm" | Module tamper alarm | Code table |
| 30/11 | "GSM module missing alarm" | GSM/GPRS module missing | Code table |
| 30/12 | "GSM no service alarm" | GSM/GPRS no service | Code table |
| 30/13 | "IP module missing alarm" | IP module missing | Code table |
| 30/14 | "IP no service alarm" | IP network lost | Code table |
| 30/15 | "Voice module missing alarm" | Voice module missing | Code table |
| 30/16 | "GSM module tamper alarm" | GSM/GPRS module tamper | Code table |
| 30/17 | "Panel tamper alarm" | Panel box tamper | Code table |

### Major 35 – special tamper

| Code | Name | Meaning | Confidence |
| --- | --- | --- | --- |
| 35/0 | Keypad lockout | Too many wrong codes on a keypad | Seen |
| 35/1 | "Voice module lockout" | Too many wrong codes by phone | Code table |
| 35/2 | "PC / app lockout" | Software or app locked out | Seen |

### Major 36 / 37 – system trouble / restore

| Minor | BabyWare name | Meaning | Confidence |
| --- | --- | --- | --- |
| 0 | Telephone Line Monitoring | Phone line cut or absent | Two sources |
| 1 | AC Failure | **Mains power lost** | Seen |
| 2 | Battery Failure | Backup battery low or missing | Two sources |
| 3 | Auxiliary Current Limit | AUX output overloaded | Two sources |
| 4 | Bell Current Limit | Siren output overloaded | Two sources |
| 5 | Bell Absent | Siren disconnected | Two sources |
| 6 | Clock | Panel clock lost | Seen |
| 7 | Global Fire Loop | Fire loop trouble | Two sources |
| 8 | "Panel Tamper" | Panel box opened | Code table |
| 9–10 | – | Future use | Code table |

### Major 38 / 39 – module trouble / restore

The minor means different things for bus modules and for the IP150. In BabyWare's buffered event data the IP150's events carry 2 in the low nibble of the partition byte, bus modules 0. For a bus module, minor2 is the module address.

| Minor | Bus module | Meaning | Confidence |
| --- | --- | --- | --- |
| 0 | Network fault | Combus wiring fault | Two sources |
| 1 | Module tamper | Module box opened | Two sources |
| 2 | ROM / RAM Error | Module memory error | Two sources |
| 3 | Module Telephone Line Monitoring | Module phone line trouble | Two sources |
| 4 | Module Fail to communicate | Module lost on the bus | Two sources |
| 5 | Printer Fault | Printer module trouble | Two sources |
| 6 | Module AC Fail | Module mains power lost | Two sources |
| 7 | Module Battery Fail | Module backup battery low | Seen |
| 8 | Module Aux. Fail | Module AUX output overloaded | Two sources |
| 9 | "IP receiver supervision fail" | IP receiver supervision lost | Code table |
| 10 | "IP receiver fail to communicate" | Report to the IP receiver failed | Code table |
| 11 | "IP receiver not registered" | IP receiver registration missing | Code table |
| 12 | Module Direct Light | Detector blinded by direct light | Code table |
| 13 | Module RF Jam | Radio jamming | Code table |
| 14 | Module VBus Fail | Bus voltage trouble | Code table |
| 15 | Module Self Test Failure | Self-test failed | Code table |
| 16 | "LAN fail" | Module LAN trouble | Code table |
| 17 | "WAN fail" | Module WAN trouble | Code table |
| 18 | Module RAM Error | Module memory check error. **On an RTX3** this is the wireless detector's anti-mask / dirty lens trouble: the IP150's own e-mail for the same event reads "Zone antimask dirty lens trouble", and the keypad shows "lens cleaning needed". The event does not say which detector. Tip: the module's serial number is in the event; RTX3 serials seen so far start with 3B. | Seen |
| 19 | "Fail to communicate with panel" | Module lost contact with the panel | Code table |
| 20 | "Fail to communicate with reader" | Access module lost its reader | Code table |
| 21 | "PGM RF supervision" | Wireless PGM supervision lost | Code table |

An earlier version of this page listed 9–21 in the order of BabyWare's restore texts (Local Bus Fail, Over Heat … Anti-Mask Fail as 15). The TM50's code table shows that order was wrong except 13, 14 and 18.

| Minor | IP150 | Meaning | Confidence |
| --- | --- | --- | --- |
| 0 | Missing IP Module | IP150 not heard on the bus | Seen |
| 1 | IP Network Fail | IP150 lost its network | Seen |
| 2–5 | IP Fail To Communicate on Receiver 1–4 | Report to an IP receiver failed | Code table |
| 6 | "IP receiver not registered" | IP receiver registration missing | Code table |

The TM50 also lists GSM/GPRS module sub-codes (0 module missing, 1 tamper, 2 RF jam, 3 no service, 4–7 GPRS fail to communicate on receiver 1–4, 8 IP receiver not registered, 9 voice module missing). How a module trouble event marks a GSM or voice module is not known yet.

### Major 45 – special events

| Code | BabyWare name | Meaning | Confidence |
| --- | --- | --- | --- |
| 45/0 | Cold start | Power-up after total power loss | Two sources |
| 45/1 | Warm Start | Panel restarted | Two sources |
| 45/2 | Test Report | Test report sent | Two sources |
| 45/3 | "Listen-in request" | Listen-in requested | Code table |
| 45/4 | Software Access | Software logged in | Seen |
| 45/5 | Software Access Finished | Software logged out | Seen |
| 45/6 | Installer on site | Installer code entered | Seen |
| 45/7 | Installer out | Installer left programming | Seen |
| 45/8 | "Failed arming" | Arming failed | Code table |

## Example: Home Assistant automation on the raw event

```yaml
automation:
  - alias: "Paradox – mains power"
    triggers:
      - trigger: mqtt
        topic: paradox/events/raw
    conditions:
      - condition: template
        value_template: "{{ trigger.payload_json.major in [36, 37] and trigger.payload_json.minor == 1 }}"
    actions:
      - action: notify.mobile_app_phone
        data:
          message: "{{ 'Mains power lost' if trigger.payload_json.major == 36 else 'Mains power restored' }}"

  - alias: "Paradox – panic"
    triggers:
      - trigger: mqtt
        topic: paradox/events/raw
    conditions:
      - condition: template
        value_template: "{{ trigger.payload_json.major == 30 and trigger.payload_json.minor in [0, 1, 2] }}"
    actions:
      - action: notify.mobile_app_phone
        data:
          message: "{{ {0: 'Emergency panic', 1: 'Medical panic', 2: 'Fire panic'}[trigger.payload_json.minor] }}"
```

Raw events are retained when `MQTT_RETAIN` is true, so Home Assistant may receive the last event again after a restart. Add a time check on the payload's `timestamp` if a replayed alarm would be a problem.

## Sources and open questions

- BabyWare 5.6.65 event database: raw data and shown name of 7,610 events, linked event by event.
- BabyWare language files (`ENU_Paradox.lan`, `hun_paradox_POWER.LAN`) and the panel's default keypad texts (`FactoryDefaultData.nx1`).
- A second EVO192's BabyWare log (335 events).
- The TM50 touch keypad's EVO firmware (v2.03, Hungarian language pack): the event texts in code order.
- The IP150's e-mail notification for an RTX3 module trouble 18.

Not yet known:
- Majors 61–64. The TM50's table reads 61 access card valid, 62 access card refused, **63 zone masked**, 64 zone mask restored. PAI's own event map has 62 access granted, 63 access denied, 64 status. Not seen live yet.
- How the GSM and voice modules are marked in module trouble events.
- Which wireless detector a module trouble 18 on an RTX3 is about.

Corrections from other installations are welcome.
