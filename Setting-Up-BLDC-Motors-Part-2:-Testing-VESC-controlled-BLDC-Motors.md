### __Opening the BLDC tool__

- cd into `bldc` directory, then `./BLDC_Tool` command to open
  - if the `BLDC_Tool` name written here is wrong, `ls` to see all files in the directory, the tool should have a fairly obvious name and be a `.exe` file type
  - `./` is essentially the 'run' command are far as I know
  - I think the `BLDC_Tool` name is co

### __Testing for Hall Effect Sensors__

- These sensors are not essential, but it is good to know if they are working.
- After reading configuration, **make sure the motor type is set to BLDC**, go to BLDC tab and switch to `Sensored` mode to see if the hall sensors are present.  Also change the sensor type in the Advanced tab to "Hall effect". Write the configuration
Then on the __Detect Parameters__ window (near bottom), change the input current to 3.00A. (6.00A is the default which is fine but 3.00A will mean the test is faster and is safer if something goes wrong)
- Select __Start detection__ and the motor will execute its test procedure. Four things could happen.
  1. Wheel spins normally, Hall sensors are detected and working, you get their values in a list in the small terminal window next to the start button.
      - Click __Apply__ button to save the values.
  2. Wheel spins normally, no hall sensors. Proceed to testing __Uncensored mode__
  3. Wheel tries to spin but locks up. You will get something like `test failed` in the terminal output. No big deal, not worth it to try again. Proceed to testing __Uncensored Mode__.
  4. Wheel doesn't spin at all. Check that everything is connected properly, and that the motor type is set to BLDC.

### __Testing Sensored mode__
- Go to rpm setting and test at 1000, 2000, 3000 rpm. If wheel spins normally, You’re good to go.

### __Testing Uncensored mode__
- Change the radio button at the top left of the BLDC tab to __Uncensored mode__, write configuration
Same procedure as testing __Sensored mode__.
	
If you ever want to revert your changes to the last saved configuration, just __Read Configuration__ again.
__Once you have a functioning configuration, write (save) configuration.__

Make sure the wheels spin with the BLDC tool before bothering testing out the drive process, if they don't work now, they won't work with the added complexity of the rest of the rover software. Most issues at this stage are wiring related.

### __Testing drive control through `rover-processes`__

- Make sure the joystick into the linux pc
- Navigate to the `rover-processes` directory
- Open up main.py and check that `USB-manager.py`, `Printer.py`, `JoystickProcess.py`, and `Drive-Process.py` lines are all uncommented
  - `main.py` is a script that calls all the uncommented processes in that list to run.
- Run the `main.py` script using `python3 main.py` command.
