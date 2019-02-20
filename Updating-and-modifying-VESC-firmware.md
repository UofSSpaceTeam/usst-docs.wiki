- Tutorial was done updating to firmware version 2.18, using the most up to date vesc-tool for ubuntu as of 2019/FEB/18.
- This is done on a linux PC, if you are totally unfamiliar with the terminal, you can still do everything in this tutorial, basic linux directory navigation commands are:.
    - `ls`: seeing all the files and directories (folders) in your current directory.
    - `cd`: moving inside a directory (going into a folder in a gui).
    - `cd ..`: moving outside a directory, basically going one ‘layer’ up.

__Firmware Changes__

- Make changes to the commands.c file as needed (using your text editor of choice).
    - When making this I was simply changing the `sub` variable (around line 124), this was added by USST to be appended 
on the end of the sent packet in the case of `COMM_GET_SUBSCRIBED` being the value received.
    - Exit text editor and use the `make` command to compile the firmware binary.
        - Reason `make` command is used is because it is shorthand for a script.
            - Basically compiles only what has been changed, so it is much faster.
- Does this by setting a bunch of targets and telling the compiler it must reach said targets.
Look to the last directory name listed when you compile and that is where the firmware binary is stored (.bin file).

- Description of `COMM_GET_SUBSCRIBED` case.
    - `COMM_GET_SUBSCRIBED` is a possible value added by USST of the type `COMM_PACKET_ID`, which can be seen in the `datatypes.h` file in the same directory as `commands.c`.
    - Happens whenever a value of the packet_id is `COMM_GET_SUBSCRIBED`.
- Sends a packet which is a buffer containing the value of `COMM_GET_SUBSCRIBED` (which arbitrarily happens to be 36), and and the `sub` variable, which is the name of the device we want the user to be aware is subscribed.


__Uploading the Firmware__

- Power to the vesc of interest.
- Open bldc tool, connect (top right, says something like VESC - ttyACM0 (number at the end may be different depending on the port I think).
- Read configuration (bottom left, check current config on VESC), if not BLDC, set it to BLDC
    - VERY BAD TO NOT HAVE IT ON BLDC control for a BLDC motor.
- Make a habit of just checking read configuration whenever you so much as think you might have changed something you didn’t want to, or first connect to a vesc. It never hurts other than meaning you need to redo any desired changes you made.
- Go to firmware tab, choose path (directory where your binary is stored, which was given to you when you compiled, then upload
- BLDC_tool might crash once the upload is complete. This is a normal annoying glitch.
- Run `USBmanager.py` and check that the device with the name you changed the `sub` var in `commands.c` to is present in the devices list.
