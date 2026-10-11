Welcome to the mqtt-raspberrypi-pico-w wiki!

## Setting up the Pico W for MQTT
https://core-electronics.com.au/guides/getting-started-with-mqtt-on-raspberry-pi-pico-w-connect-to-the-internet-of-things/
Note: This will create the lib folder in Pico W. This is included in source repository since the files are not that large.

## secrets.json
A file in the project's root directory that stores clear text credentials such as username, password and wifi access (will only work with 2.4 GHz WiFi). Create a separate credentials for use in this project, do not use your existing credentials. 

**Live credentials are stored in Bitwarden.**

```
{
  "mqtt": {
    "host": "10.0.0.120",
    "username": "your-mqtt-user",
    "password": "your-mqtt-password",
    "clientid": "redwood-iloilo",
    "tankid": 3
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

## sonarqube
Add a new project in your sonarqube server

Download the scanner and add the extracted folder to the root directory.

Run the scanner. Use the token saved in Bitwarden.
```
C:\src\mqtt-raspberrypi-pico-w>.\sonar-scanner-6.2.1.4610-windows-x64\bin\sonar-scanner.bat -D"sonar.projectKey=mqtt-raspberrypi-pico-w" -D"sonar.sources=src" -D"sonar.host.url=https://your.sonarqube-server.com" -D"sonar.token=your-token"
```


