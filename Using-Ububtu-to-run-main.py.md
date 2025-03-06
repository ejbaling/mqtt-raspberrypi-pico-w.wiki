## References
* https://github.com/dhylands/rshell
* https://youtu.be/udI-dNcI18Y?si=qyq8lCe3PHDoBz4F
* https://www.instructables.com/Getting-Started-With-REPL-on-Raspberry-Pi-Pico-Usi/

## Operating System: Ubuntu 23.10 (Mantic Minotaur)

## Install rshell
```
sudo apt install pyboard-rshell
```
## Serial Port Permissions
Under linux, the USB serial ports are owned by root and typically have a group of dial-out (for ubuntu). In order for rshell (or any terminal emulator) to access the serial port, you'll need to ensure that your user account has sufficient privilege. One way to do this is to ensure that your user is added to the dial-out group, execute:
```
sudo usermod -a -G dialout $USER
```