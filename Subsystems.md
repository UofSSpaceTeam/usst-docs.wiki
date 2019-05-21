# Drive Subsystem
The drive system consists of the six wheel motors, VESCs, and drive_process.py This can take commands from either manual_drive_control_process.py and a xbox controller, or some type of autopilot system

The VESCs are configured by connecting them to a PC running VESCTool. They run the latest firmware, and are configured in FOC mode via the wizard. Each vesc should have its 'Name' field set to one of LF, LC, LR, RF, RC, RR to define which wheel it is. This is how the software identifies them.

Todo: Is it actually the name field? How do we get the sensors configured? Should we muck with current limits?

# Arm Subsystem
The arm consists of six joints. The shoulder, elbow, and wrist, each with bending and rotation. Each of the joints has an encoder capable of measuring relative movement, but not absolute position, requiring them to be homed on startup. The wrist and shoulder rotations don't need to be homed, as we don't need their absolute positions for the inverse kinematics calculations.

The homing process may be manual, where the arm is manipulated manually into a specific position, joint-by-joint, or it can be automated with encoders.

The arm is controlled by a 3Dconnexion Spacemouse. Inverse kinematics are used to match the motions of the grabber to the input on the spacemouse, with the reference frame being the camera mounted on the end of the arm.

Three processes manage the movement of the arm. arm_control.py reads inputs from the spacemouse and sends sends them to an endpoint in arm_main.py. These are sent as x, y, z, pitch, roll, and yaw velocities. arm_main_process runs on a raspberry pi in the rover, and handles the inverse kinematics to translate these into the desired positions of each motor on the arm. It then sends these to the wireless receivers in each segment of the arm to drive the motors, and receive feedback from encoders and endstops. A third process, arm_renderer.py, receives position data from the main program, and renders a 3d image of the arm for debugging.