[Starting with the single board](https://organicmonkeymotion.wordpress.com/2020/01/03/final-opensprinklette-designs-for-now/).

If you don't wan't to use my firmware then ESPHome sprinkler.yaml file below will allow control of relays from home-assistant.  This version is for when you use Version 1 of the Wemos D1 mini relay shield.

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
    pin: GPIO5
    id: zone_1
```

This version is for when you use Version 2 of the Wemos D1 mini relay shield.  This assumes 1, you have changed the solder jumper on the relay shield so that D0 instead of D1 is driving the relay.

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
    pin: GPIO16
    id: zone_1
```
What is not here is in this example, and is therefore an exercise for the reader, is config for:
1. The I2C port.
2. The SPI port.
3. Any of the other available pins.