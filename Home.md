Welcome to the mqtt-raspberrypi-pico-w wiki!

## Setting up the Pico W for MQTT
https://core-electronics.com.au/guides/getting-started-with-mqtt-on-raspberry-pi-pico-w-connect-to-the-internet-of-things/
Note: This will create the lib folder in Pico W. You don't have to worry about this not included in your repository.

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
2. Open Thonny IDE.
3. Update secrets.json. Will only connect to 2.4 GHz WiFi.
4. Open main.py from saved in Pico W. Don't forget to update the file in your repository whenever you update this file.
5. Click the run icon.
6. In Home Assistant, go to Settings->Integrations->MQTT->CONFIGURE.
7. Enter [/sh/water-pump] in "Topic to subscribe to" field.
8. Click START LISTENING. You should be able to see posted messages from Pico W.

