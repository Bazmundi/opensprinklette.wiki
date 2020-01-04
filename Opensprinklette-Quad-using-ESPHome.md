You can use the following yaml definition to build as ESPHome version for Opensprinklette quad.

```
esphome:
  name: sprinkler
  platform: ESP8266
  board: d1

wifi:
  ssid: "Your router ssid"
  password: "Your router password"

  manual_ip:
    static_ip: 192.168.0.101
    gateway: 192.168.0.1
    subnet: 255.255.255.0
    dns1: <your dns 1>
    dns2: <your dns 2>

  # Enable fallback hotspot (captive portal) in case wifi connection fails
  ap:
    ssid: "Sprinkler Fallback Hotspot"
    password: "auto generated"

captive_portal:

# Enable logging
logger:


# Enable Home Assistant API
api:
  password: "your api password"

ota:
  password: "your ota password"

switch:
  - platform: gpio
    name: "Zone 1"
    pin: GPIO14
    id: zone_1
  - platform: gpio
    name: "Zone 2"
    pin: GPIO2
    id: zone_2
  - platform: gpio
    name: "Zone 3"
    pin: GPIO0
    id: zone_3
  - platform: gpio
    name: "Zone 4"
    pin: GPIO4
    id: zone_4


```