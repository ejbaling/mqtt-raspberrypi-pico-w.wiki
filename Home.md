Welcome to the mqtt-raspberrypi-pico-w wiki!

## Setting up the Pico W for MQTT
https://core-electronics.com.au/guides/getting-started-with-mqtt-on-raspberry-pi-pico-w-connect-to-the-internet-of-things/

## secrets.json
A file in the project's root directory that stores clear text credentials such as username, password and wifi access. Not in github, saved in computer and the board. Create a separate credentials for use in this project, do not use your existing credentials.
```
{
  "mqtt": {
    "host": "10.0.0.120",
    "username": "your-mqtt-user",
    "password": "your-mqtt-password"
  },
  "wifi": {
    "ssid": "your-wifi-ssid",
    "password": "your-wifi-password"
  }
}
```

## How to run
1. Insert the Raspberry Pi Pico USB to your PC.
2. Open Thonny IDE
2.  
