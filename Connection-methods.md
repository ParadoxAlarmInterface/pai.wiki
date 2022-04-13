Currently we allow next connection methods:
* [Serial connection](#serial-connection)
* [IP module connection (IP100, IP150)](#ip-module-connection-IP100-IP150)
* [Serial Over IP](#serial-over-ip-esp32) (ESP32)

# Serial connection
All wire connections you do at your own risk. It is very easy to burn your board if you plug something wrong.

Panel's serial port should be vacant to use this method.

For serial connection you will need a USB-TTL module or a level shifter if you want to connect to RPI directly.
Do not power you RPI from the Serial's AUX+.

## Paradox serial connector on the board:
```
┌───────┐
│ Rx   ┌╵
│ Tx   │
│ GND  │
│ AUX+ └╷
└───────┘
```
If you want a pretty connection then you can buy some of [these](https://www.ebay.com/itm/40-Sets-2-3-4-5P-2-54mm-Pitch-Terminal-Housing-Pin-Header-Connector-Adaptor-Kit/263446969764?ssPageName=STRK%3AMEBIDX%3AIT&_trksid=p2057872.m2749.l2649)
 (a clamper tool required):

**Do not connect AUX+. It is 12V.**

RX/TX are 5V.

For serial connection usually you will need to use TX/RX/GND. If you use optocouplers, probably TX/RX will be sufficient.

### Configuration
```yaml
# Connection Type
CONNECTION_TYPE: Serial  		# Serial or IP

# Serial Connection Details
SERIAL_PORT: '/dev/ttyS1' 		# Pathname of the Serial Port
SERIAL_BAUD: 9600                       # 9600 for SP/MG. For EVO: Use 38400(default setting) or 57600
```

#### EVO192 Baud rate
EVO192 supports 38400(default setting for panel) or 57600. See panel's manual how to select a faster speed. This is main performance bottleneck, we do not want to fly slow :).

Got this log line?
```
PAI.paradox.paradox - Failed to connect: Panel did not replied to InitiateCommunication
```
It is possible that you have baud rate mismatch between PAI config and Panel settings.


#### Finding right serial port in Hass.io

Your Hass.io instance `Supervisor` -> `System` -> `Host system` -> `Hardware` button -> serial block

---

# IP module connection (IP100, IP150)
PAI can communicate with the panel using IP100, IP150, IP150+, IP150S connection locally or via Paradox Cloud(SWAN).

SWAN connection is possible but is not recommended. Do not abuse it with PAI or Paradox can become angry some day.

Connection process is reverse engineered from Babyware connection process. Unfortunately no public documentation available about this process.

Firmwares supported:
* **version < 4.x** - Local connection
* **4.x <= version < 4.40.004** - Only SWAN (Paradox cloud) connection. Consider updating your IP150 module's firmware to use local connection.
* **version >= 4.40.004** - Local connection, SWAN (Paradox cloud) connection

It is recommended to configure your panel to highest possible baud rate for better performance. See your panel's user manual for available settings.

## Local network connection
For IP150 firmware versions: **< 4.x and >= 4.40.004**

WARNING: When PAI will be connected to your IP150 module you will **not** be able to use Insite Gold. Only one connection at a time is supported by IP150 modules. There are some exceptions from this rule but details are unknown.

### Configuration
```yaml
# Connection Type
CONNECTION_TYPE: IP  		# Serial or IP

# IP Connection Details
IP_CONNECTION_HOST: '192.168.1.10' # IP Module address when using direct IP Connection
IP_CONNECTION_PORT: 10000          # IP Module port when using direct IP Connection
IP_CONNECTION_PASSWORD: paradox    # IP Module password. "paradox" is factory default.
```

**Make sure `IP_CONNECTION_SITEID` and `IP_CONNECTION_EMAIL` is NOT set. Otherwise PAI will work via Cloud (SWAN)**

### (optional) Lock IP150 firmware updates
Notice: It was reported that IP module will start rebooting periodically if you fully disable all outbound connections for it.

One of the options how to disable all outbound connections:
1. Log in to the web interface and disable SWAN.
2. Set your IP150 to a static IP and set gateway to 0.0.0.0

This is to disable any future automatic updates as IP150 checks for updates on boot and updates itself.
Once you get a stable connection you do not need new firmware versions.

If you want to install new firmware check [Compatibility](./Compatibility) page to make sure latest version works with PAI.

## Cloud connection (SWAN) _(not recommended)_
For IP150 firmware versions: **> 4.x**

Reason for _(not recommended)_:
* https://github.com/CriticalSecurity/paradox
* Periodic dropouts/restarts
* Possible banning (PAI keeps connection 24/7/365)
* Hard to debug reconnection problems

### Configuration
```yaml
# Connection Type
CONNECTION_TYPE: IP.                    # Serial or IP

IP_CONNECTION_SITEID: '<siteid>'.       # SITE ID. IF defined, connection will be made through this method.
IP_CONNECTION_EMAIL: 'myemail@email.my' # Email registered in the site
IP_CONNECTION_PANEL_SERIAL:             # Use a specific panel. Set it to empty to use the first
```

`IP_CONNECTION_HOST` and `IP_CONNECTION_PORT` will be ignored.

---

# Serial Over IP (ESP32)
You can damage your hardware if you are not careful, aka the usual disclaimer.
 
I have tested a few MCU's and have found the ESP32 DOit Wrooom32 DEVKITv1
Very Reliable due to the hardware Serial Port. 
I do not use protection on mine, but if you feel like you want to OPTO isolate 
or use logic level converters you should and it most likely recommended.
Mine works fine for the TX and RX with no issues.
My Wemos D1 Mini that I ran without protection only worked for a while, 
I think it's mainly due to the the 5v connecting directly to the header.
(if you "need" ethernet you can investigate a MCU with ethernet)
I personally took on this for my Alarm as Lightning damaged my IP150 several times, 
and with Wireless and a single source of power I sleep easier. 

* You will need basic electronic skills and an understanding of the Arduino Framework.

I will update the design in more detail if needed
```
 Equipment Used
 *ESP32
 *LM2956 Breakout board (set to 5.0V )
 *USB Cable for ESP32 (that can be cut) [to connect between Lm and ESP]
 *Pin connector XH2.54 (4-Pin PWM Fan Female Connector (White)) [to connect to panel]
 *Connection for pinout below (I modified my existing IP150 Cable) 
```
The Pinout is as per the serial pinout above


```
Serial on Panel         LM2956            ESP32
┌───────┐               
│ Rx   ┌╵   == > == > == > == > == > == > TX2 
│ Tx   │    == > == > == > == > == > == > RX2 
│ GND  │    == > IN(-)   ->   OUT(-) == > USB GND 
│ AUX+ └╷   == > IN(+)   ->   OUT(+) == > USB 5V
└───────┘
```
The LM needs to be set to 5v before connecting the Node
the USB cable needs to be connected to the 5v output and then to the ESP32 to power the ESP 
* It is possible to connect the 5v directly to pin GND and 5v but this bypasses the protection afforded by the USB

You can follow the instructions edit and load the following:
https://github.com/espressif/arduino-esp32/blob/master/libraries/WiFi/examples/WiFiTelnetToSerial/WiFiTelnetToSerial.ino
once done and available on your network you can connect it to your wifi and test it/locate the IP.

Updated code:
https://github.com/cybertza/PAI-ESP32
 * added ESPhome example as well (its not tested with pannel, but on the bench it works, it then leverages off the ESPHome stack to keep the device alive, can also add a relay to add to an Panic input if you wanted to do something to that effect).


The following settings needs to be set in your config
```yaml
# Connection Type
CONNECTION_TYPE: IP  		# Serial or IP

# IP Connection Details
IP_CONNECTION_HOST: '192.168.1.10' # Address of the ESP32
IP_CONNECTION_PORT: 23             # Port of the ESP32
IP_CONNECTION_PASSWORD: 'paradox'  # IP Module password. "paradox" is factory default.
IP_CONNECTION_BARE: true           # Used this for base Serial over TCP tunnels
```

# **UPDATE - In case if fail to connect then please follow the bellow code**

**The following settings needs to be set in your config**

```yaml
# Connection Type
CONNECTION_TYPE = IP  		# Serial or IP

# IP Connection Details
IP_CONNECTION_HOST = '192.168.1.10' # Address of the ESP32
IP_CONNECTION_PORT = 23             # Port of the ESP32
IP_CONNECTION_PASSWORD = 'paradox'  # IP Module password. "paradox" is factory default.
IP_CONNECTION_BARE = True           # Used this for base Serial over TCP tunnels

**And on any other command you try to activate then use "=" instead of ":"  for example **

LOGGING_LEVEL_CONSOLE = 20
LOGGING_LEVEL_FILE = 40
CONNECTION_TYPE = IP  		# Serial or IP

# IP Connection Details
IP_CONNECTION_HOST = '192.168.1.10' # Address of the ESP32
IP_CONNECTION_PORT = 23             # Port of the ESP32
IP_CONNECTION_PASSWORD = 'paradox'  # IP Module password. "paradox" is factory default.
IP_CONNECTION_BARE = True           # Used this for base Serial over TCP tunnels

PASSWORD = '0000'                  # default password, if you are using any other password please change it here

MQTT_ENABLE = True                 # Activate the MQTT 
MQTT_HOST =  '192.168.1.xxx'       # MQTT server ip
MQTT_PORT =  1883                  # MQTT server port
MQTT_USERNAME = 'user'             # MQTT server user
MQTT_PASSWORD = 'pass'             # MQTT server pass
MQTT_BASE_TOPIC = 'paradox'
MQTT_KEEPALIVE = 60
KEEP_ALIVE_INTERVAL = 10

```

## Also if someone want to run PAI over synology - Docker then 

![Step 1](https://user-images.githubusercontent.com/20454403/161628607-8e192a32-ee93-4eec-9fbe-c82ad75dc410.jpg)

Create a folder on docker, pai then inside on pai create a folder config and there add the pai.conf

![Step 2](https://user-images.githubusercontent.com/20454403/161628624-6f7baa23-e8dc-415c-9e0d-7076680055cb.jpg)

## For users are using ESP8266 d1

![ESP8266 to Paradox](https://user-images.githubusercontent.com/20454403/163097125-aa33bce4-b8ee-497e-b0f2-25b3236a166d.jpg)

and the code for this (Don't forget to change SSID and Password and IP and subnet and gateway)


`#include <ESP8266WiFi.h>`
`#include <ESP8266WiFiMulti.h>`
`#include <ArduinoOTA.h>`
`#include <ESP8266mDNS.h>`
`#include <WiFiUdp.h>`
`#include <ArduinoOTA.h>`
`ESP8266WiFiMulti wifiMulti;`
`//variabls for blinking an LED with Millis`
`#define LED 2`
 `// ESP32 Pin to which onboard LED is connected`
`unsigned long previousMillis = 0;  // will store last time LED was updated`
`const long interval = 3000;  // interval at which to blink (milliseconds)`
`int ledState = LOW;  // ledState used to set the LED`
`//how many clients should be able to telnet to this ESP32`
`#define MAX_SRV_CLIENTS 1`
`const char* ssid = "xxxxxxxxxxxx";`
`const char* password = "xxxxxxxx";`

`// Set your Static IP address`
`IPAddress local_IP(192, 168, xxx, xxx);`
`// Set your Gateway IP address`
`IPAddress gateway(192, 168, xxx, xxx);`

`IPAddress subnet(255, 255,255, 0);`
`IPAddress primaryDNS(192, 168, xxx, xxx);   //optional`
`IPAddress secondaryDNS(192, 168, xxx, xxx); //optional`



`WiFiServer server(23);`
`WiFiClient serverClients[MAX_SRV_CLIENTS];`

`void wifisetup(){`
    `Serial1.println("Connecting Wifi ");`
  `for (int loops = 10; loops > 0; loops--) {`
    `if (wifiMulti.run() == WL_CONNECTED) {`
      `Serial1.println("");`
      `Serial1.print("WiFi connected ");`
      `Serial1.print("IP address: ");`
      `Serial1.println(WiFi.localIP());`
      `break;`
    `}`
    `else {`
      `Serial1.println(loops);`
      `delay(1000);`
    `}`
  `}`
  `if (wifiMulti.run() != WL_CONNECTED) {`
    `Serial1.println("WiFi connect failed");`
    `delay(1000);`
    `ESP.restart();`
`}`
`}`

`void setup() {`
  
  `Serial1.begin(115200);`
  `Serial1.println("\nConnecting");`
  `pinMode(LED,OUTPUT);`
  `digitalWrite(LED,  LOW);`

   `// Configures static IP address`
  `if (!WiFi.config(local_IP, gateway, subnet, primaryDNS, secondaryDNS)) {`
    `Serial1.println("STA Failed to configure");`
  `}`

  `wifiMulti.addAP(ssid, password);`
  `//wifiMulti.addAP("x1", "x1");`
  `wifisetup();`

  `// }`

  `//start UART and the server`
  `Serial.begin(9600);`
  `server.begin();`
  `server.setNoDelay(true);`




  `Serial1.print("Ready! Use 'telnet ");`
  `Serial1.print(WiFi.localIP());`
  `Serial1.println(" 23' to connect");`
`}`

`int count;`
`void loop() {`
  `uint8_t i;`

  
  `unsigned long currentMillis = millis();`
  `if (currentMillis - previousMillis >= interval) {`
  `// save the last time you blinked the LED`
  `previousMillis = currentMillis;`
  `// if the LED is off turn it on and vice-versa:`
  `ledState = not(ledState);`
  `// set the LED with the ledState of the variable:`
  `digitalWrite(LED,  ledState);`
  `}`


  `if (wifiMulti.run() == WL_CONNECTED) {`
    `//check if there are any new clients`
 
    `count = 0;`
    `if (server.hasClient()){`
      `for(i = 0; i < MAX_SRV_CLIENTS; i++){`
        `//find free/disconnected spot`
        `if (!serverClients[i] || !serverClients[i].connected()){`
          `if(serverClients[i]) serverClients[i].stop();`
          `serverClients[i] = server.available();`
          `if (!serverClients[i]) Serial1.println("available broken");`
          `Serial1.print("New client: ");`
          `Serial1.print(i); Serial1.print(' ');`
          `Serial1.println(serverClients[i].remoteIP());`
          `break;`
        `}`
      `}`
      `if (i >= MAX_SRV_CLIENTS) {`
        `//no free/disconnected spot so reject`
        `server.available().stop();`
      `}`
    `}`
    `//check clients for data`
    `for(i = 0; i < MAX_SRV_CLIENTS; i++){`
      `if (serverClients[i] && serverClients[i].connected()){`
        `if(serverClients[i].available()){`
          `//get data from the telnet client and push it to the UART`
          `while(serverClients[i].available()) {Serial.write(serverClients[i].read());`
            `// if the LED is off turn it on and vice-versa:`
  `ledState = not(ledState);`
  `// set the LED with the ledState of the variable:`
  `digitalWrite(LED,  ledState);}`
        `}`
      `}`
      `else {`
        `if (serverClients[i]) {`
          `serverClients[i].stop();`
        `}`
      `}`
    `}`
    `//check UART for data`
    `if(Serial.available()){`
      `size_t len = Serial.available();`
      `uint8_t sbuf[len];`
      `Serial.readBytes(sbuf, len);`
      `//push UART data to all connected telnet clients`
      `for(i = 0; i < MAX_SRV_CLIENTS; i++){`
        `if (serverClients[i] && serverClients[i].connected()){`
          `serverClients[i].write(sbuf, len);`
          `delay(1);`
            `ledState = not(ledState);`
            `// set the LED with the ledState of the variable:`
            `digitalWrite(LED,  ledState);`
        `}`
      `}`
    `}`
  `}`
  `else {`
    `Serial1.println("WiFi not connected!");`
    `for(i = 0; i < MAX_SRV_CLIENTS; i++) {`
      `if (serverClients[i]) serverClients[i].stop();`
    `}`
    `wifisetup();`
    `}`

  `}`





Credits to @CyberTza

Some more info in this ticket: https://github.com/ParadoxAlarmInterface/pai/issues/198#issuecomment-771388699