# Drive Subsystem
The drive system consists of the six wheel motors, VESCs, and drive_process.py This can take commands from either manual_drive_control_process.py and a xbox controller, or some type of autopilot system

The VESCs are configured by connecting them to a PC running VESCTool. They run the latest firmware, and are configured in FOC mode via the wizard. Each vesc should have its 'Name' field set to one of LF, LM, LB, RF, RM, RB to define which wheel it is. This is how the software identifies them.

Todo: Is it actually the name field? How do we get the sensors configured? Should we muck with current limits?

