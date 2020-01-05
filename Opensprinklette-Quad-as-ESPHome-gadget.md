[Starting with the quad board.](https://organicmonkeymotion.wordpress.com/2020/01/03/final-opensprinklette-designs-for-now/).

If you don't wan't to use my firmware then ESPHome sprinkler.yaml file below will allow control of relays from home-assistant.

```
esphome:
  name: sprinkler
  platform: ESP8266
  board: d1

wifi:
  ssid: "Your router ssid"
  password: "your router password"

  manual_ip:
    static_ip: <static IP of your choice>
    gateway: <your gateway IP>
    subnet: <your subnet mask, 255.255.255.0 is a good place to start>
    dns1: <your dns 1>
    dns2: <your dns 2>

  # Enable fallback hotspot (captive portal) in case wifi connection fails
  ap:
    ssid: "Sprinkler Fallback Hotspot"
    password: "auto-generated for you"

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