## References
* https://github.com/dhylands/rshell
* https://youtu.be/udI-dNcI18Y?si=qyq8lCe3PHDoBz4F
* https://www.instructables.com/Getting-Started-With-REPL-on-Raspberry-Pi-Pico-Usi/
* https://core-electronics.com.au/videos/raspberry-pi-pico-how-to-flash-a-micropython-script-with-rshell

## Operating System: Ubuntu 23.10 (Mantic Minotaur)

## Download the correct MicroPython UF2 file for your board
Connect the micro-usb cable to the Raspberry Pico W. Press the bootsel button before inserting the other end of the cable to the server's USB port.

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
Download the MicroPython UF2 file from this page https://micropython.org/download/RPI_PICO/

Transfer file to remote ubuntu machine where your RPI Pico W is connected.
From your windows computer run
```
scp RPI_PICO_W-20241129-v1.24.1.uf2 emmanuel@<ip-address>:/home/emmanuel/
```

ssh to the remote machine. From your home directory where the UF2 file is located, copy the UF2 file to Pico W.
```
cp RPI_PICO_W-20241129-v1.24.1.uf2 /mnt/pico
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
ls -l /pyboard
cp main.py secrets.json /pyboard
```
