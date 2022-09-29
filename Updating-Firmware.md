For flashing Firmware onto the device you will either need a standalone `*.elf` file or functioning developmentent Environment for the *gascounter module*.

## Development Environment
1. Start Microchip Studio
2. Choose appropriate buildconfiguration
3. Connect the power debugger via the 6-Pin connector and adapter to the gascounter modul.




## Standalone `.elf` File
In the following, a step-by-step guide using a Windows computer:
1.	Install [Microship Studio ](https://www.microchip.com/en-us/development-tools-tools-and-software/microchip-studio-for-avr-and-sam-devices)
2.	_-only perform this step if not already done- _
Once installed, add the program path of the programm “atbackend” to the system environment variables: search for environment variables, in the window “environment variables” at the bottom in “system variables” click on “Path”, edit and add the following as a new path: 
```
C:\Program Files (x86)\Atmel\Studio\7.0\atbackend
```
3.	To see if the environment variable was set correctly, open a command prompt, and enter `atprogram`. A list with possible options should now be printed on the screen.
4.	Take off the cover of the level meter to be updated. Take off the daughterboard covering the debugging connector by possibly unscrewing a 
5.	Open Microchip Studio, click on “Tools” in the toolbar and then open “Command Prompt”
6.	**Only (!)** type in the following command, but replace `Path_to_firmware.elf` by the actual path where the firmware file is stored (e.g. `C:\users\...\Levelmeter_Firmware.elf`) :

```
atprogram -t powerdebugger -i ISP -cl 1MHZ -d atmega1284p program -c -f Path_to_firmware.elf –verify
```

7.	Connect the power debugger via the 6-Pin connector and adapter to the gascounter module and enter the command previously written in the command prompt. When the device reboots and displays the current firmware version, the process is complete.
confirmation in the command prompt window:
<img src="https://user-images.githubusercontent.com/67809800/152876678-4bdb92a4-a087-4786-ad2b-d2b5b82d4e0b.png" width=450>

8.	The firmware has now been updated and the gascounter module can be reassembled.





