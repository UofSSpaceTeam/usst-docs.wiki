- Tutorial was done updating to firmware version 2.18, using the most up to date vesc-tool for ubuntu as of 2019/FEB/18.
- This is done on a linux PC, if you are totally unfamiliar with the terminal, you can still do everything in this tutorial, basic linux directory navigation commands are:.
    - `ls`: seeing all the files and directories (folders) in your current directory.
    - `cd`: moving inside a directory (going into a folder in a gui).
    - `cd ..`: moving outside a directory, basically going one ‘layer’ up.

__Firmware Changes__

- Make changes to the `commands.c` file as needed (if you're stuck with vi, here's all the commands you'll need: http://rcsg-gsir.imsb-dsgi.nrc-cnrc.gc.ca/documents/basic/node168.html), which is in the .`bldc` directory.
    - When making this I was simply changing the `sub` variable (around line 126), this was added by USST to be appended 
on the end of the sent packet in the case of `COMM_GET_SUBSCRIBED` being the value received.
    - Exit text editor and use the `make` command to compile the firmware binary.
        - `make` is an incremental build system, plenty of tutorials can be found online and it should be covered in CMPT 214: https://www.gnu.org/software/make/.
            - Basically compiles only what has been changed since last compile, so it is much faster.
- Does this by setting a bunch of targets and telling the compiler it must reach said targets.
Look to the last directory name listed when you compile and that is where the firmware binary is stored (should be `build/BLDC_4_ChibiOS.bin`).

- Description of `COMM_GET_SUBSCRIBED` case.
    - `COMM_GET_SUBSCRIBED` is a new packet id for a vesc message added by USST to the enum `COMM_PACKET_ID`, which can be seen in the `datatypes.h` file in the same directory as `commands.c`.
    - When the VESC recieves a packet, it gets passed into the `commands_process_packet` function which determines what to do with the packet by looking at the first byte of the data (the packet id), and performs a different action depending on it's value.
    - In the case that the packet id is `COMM_GET_SUBSCRIBED` (currently happens to be 36), we create a new packet with the packet id of `COMM_GET_SUBSCRIBED` and the rest of the bytes filled with the characters that make up the `sub` variable and send that back. The value of the `sub` variable is used to identify the VESC that sent it so that our higher level software knows where to send subsequent messages without needing to hard code serial ports.


__Uploading the Firmware__

- Power to the vesc of interest.
- Open bldc tool which is in the `bldc-tool` directory using ./BLDC_Tool (in general (./<name> to run a scirpt/program). Connect to the vesc of interest (top right, says something like VESC - ttyACM0 (number at the end may be different depending on the port I think).
- Go to firmware tab, choose path (directory where your binary is stored, which was given to you when you compiled, then upload
- BLDC_tool might crash once the upload is complete. This is a normal annoying glitch.
- Open the tool again, and read configuration (bottom left, check current config on VESC), if not BLDC, set it to BLDC
    - VERY BAD TO NOT HAVE IT ON BLDC control for a BLDC motor.
- Make a habit of just checking read configuration whenever you so much as think you might have changed something you didn’t want to, or first connect to a vesc. It never hurts other than meaning you need to redo any desired changes you made.
- Run `USBmanager.py` and check that the device with the name you changed the `sub` var in `commands.c` to is present in the devices list.