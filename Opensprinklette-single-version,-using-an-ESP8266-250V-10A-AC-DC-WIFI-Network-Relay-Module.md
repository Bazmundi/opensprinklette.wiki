If you are using [this arrangement](https://organicmonkeymotion.wordpress.com/2020/01/04/hint/) then the following ESPHome yaml will drive your relay on GPIO4 and then listen to the input line on GPIO5.  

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
    pin: GPIO4
    id: zone_1
binary_sensor:
  - platform: gpio
    name: "Input"
    pin: GPIO5
```