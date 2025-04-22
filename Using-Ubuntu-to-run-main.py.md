## References
* https://github.com/dhylands/rshell
* https://youtu.be/udI-dNcI18Y?si=qyq8lCe3PHDoBz4F
* https://www.instructables.com/Getting-Started-With-REPL-on-Raspberry-Pi-Pico-Usi/
* https://core-electronics.com.au/videos/raspberry-pi-pico-how-to-flash-a-micropython-script-with-rshell

## Operating System: Ubuntu 23.10 (Mantic Minotaur)

## Download the correct MicroPython UF2 file for your board
Connect the micro-usb cable to the Raspberry Pico W. Press the bootsel button before inserting the other end of the cable to the server's USB port.

_If you are updating the board remotely while it is connected via usb. To get the board in bootloader mode ready for the firmware update, execute machine.bootloader() at the MicroPython REPL. Follow the same steps below._

Run the command if the pico is detected
```
lsusb
```
Look for "Raspberry Pi RP2 Boot"

Run the command to identify the device
```
lsblk
```
Create the directory for the mount point and mount the device
```
sudo mkdir /mnt/pico
sudo mount /dev/sdc1 /mnt/pico
```

Create directories in the remote computer's home directory.
```
mkdir rpi-pico-w
mkdir rpi-pico-w/lib
mkdir rpi-pico-w/lib/micropython_umqtt.simple-1.3.4.dist-info
mkdir rpi-pico-w/lib/umqtt
```

Download the MicroPython UF2 file from this page https://micropython.org/download/RPI_PICO/

Transfer file to remote ubuntu machine where your RPI Pico W is connected.
From your windows computer run
```
scp RPI_PICO_W-20241129-v1.24.1.uf2 emmanuel@<ip-address>:/home/emmanuel
scp C:\src\mqtt-raspberrypi-pico-w\lib\micropython_umqtt.simple-1.3.4.dist-info\*.py emmanuel@<ip-address>:/home/emmanuel/rpi-pico-w/lib/micropython_umqtt.simple-1.3.4.dist-info
scp C:\src\mqtt-raspberrypi-pico-w\lib\umqtt\simple.py emmanuel@<ip-address>:/home/emmanuel/rpi-pico-w/lib/umqtt
scp C:\src\mqtt-raspberrypi-pico-w\main.py emmanuel@<ip-address>:/home/emmanuel/rpi-pico-w
scp C:\src\mqtt-raspberrypi-pico-w\secrets.json emmanuel@<ip-address>:/home/emmanuel/rpi-pico-w
```

ssh to the remote machine. From your home directory where the UF2 file is located, copy the UF2 file to Pico W.
```
sudo cp RPI_PICO_W-20241129-v1.24.1.uf2 /mnt/pico
```

## Install rshell
```
sudo apt install pyboard-rshell
```
## Serial Port Permissions
Under linux, the USB serial ports are owned by root and typically have a group of dial-out (for ubuntu). In order for rshell (or any terminal emulator) to access the serial port, you'll need to ensure that your user account has sufficient privilege. One way to do this is to ensure that your user is added to the dial-out group, execute:
```
sudo usermod -a -G dialout $USER
```

## Access the Pico Board
```
sudo rshell
```
Type `help` for available commands

Copy main.py and secrets.json (including all required libraries) to the root directory
```
mkdir /pyboard/lib
mkdir /pyboard/lib/micropython_umqtt.simple-1.3.4.dist-info
mkdir /pyboard/lib/umqtt
cp rpi-pico-w/lib/micropython_umqtt.simple-1.3.4.dist-info/METADATA.py /pyboard/lib/micropython_umqtt.simple-1.3.4.dist-info
cp rpi-pico-w/lib/micropython_umqtt.simple-1.3.4.dist-info/RECORD.py /pyboard/lib/micropython_umqtt.simple-1.3.4.dist-info
cp rpi-pico-w/lib/umqtt/simple.py /pyboard/lib/umqtt
cp rpi-pico-w/main.py /pyboard
cp rpi-pico-w/secrets.json /pyboard
```
## Execute scripts in your Pi board
Type repl while inside rshell
```
repl
```
### Check what Pico board you have
```
from os import uname
print(uname()[4])
```
This will print something like "Raspberry Pi Pico W with RP2040"
### Print the string "Hello World!"
```
>>>print("Hello World!)
```
### Toggle onboard LED
```
>>>led = Pin(25, (Pin.OUT)
>>>led.toggle()
```
### Get onboard temperature
```
>>> from machine import ADC
>>> from machine import Pin
>>> temp_sensor = ADC(4)
>>> adc_value = temp_sensor.read_u16()
>>> voltage = adc_value * (3.3 / 65535.0)
>>> temperature_celsius = 27 - (voltage - 0.706) / 0.001721
>>> print("Internal Temperature:", temperature_celsius, "C")
```
### Execute main.py inside repl
```
>>> exec(open("main.py").read())
```

### Tips & Tricks - may work or may not
If you somehow got stuck on "Trying to connect to REPL" when executing rshell. Then execute
```
fuser -k /dev/ttyACM0
picocom /dev/ttyACM0
```
While in picocom, not sure how I got to the repl prompt but here is the screenshot.
![Screenshot 2025-04-18 141038](https://github.com/user-attachments/assets/c9bc4262-9ec1-4d60-a043-c5fe4c057dac)
Use the the command to exit picocom
```
ctrl-A
ctrl-X
```
