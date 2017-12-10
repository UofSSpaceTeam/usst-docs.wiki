# About
A slightly less organized collection of system ideas and specifications. Once details are finalized they are put into the system specification for that module.

Please feel free to make non-destructive edits. If the edit is destructive and you are not Liam or Austin, please create a ticket for it to be removed!

Needs some formatting love. :dancers: 
# Modules
## Battery management system 
- using dev kit. Reading through data sheet.
## GUI
- All GUI related tickets and information can be found in the gui-software repo

## CPU
- used Raspberry II last year. Worked well. May keep the same thing, or try 
	something new - e.g. Intel Edisons (rover is going to host server) (Edison does better	
	for hosting anything web-based).
	Atmel Cortex (not for main computer module - micro controller for arm).
	Design a new motherboard.
	Must choose new embedded computer 
		Banana Pi?
		Edison
                Pi Compute Module
                Beaglebone Black
        Data logging is an interesting new approach

## Inter-Rover Communication
	I2C BUS - was reliable last year. If one module fails, everything stops. 
	CAN BUS - hopefully does not have this issue

## Main Communications
- Will probably continue using 5.8GHz (don't touch antenna or stand in front of it)
- Need to create an interface if a compute module is used vs SBC

## Drive board
	Design a new motherboard. 
	*shunt connection* 
	look into inductor / resistor loop in order to minimize back EMF
	Mohamed is interested in working on it.
	brushed vs brushless
	potentially purchase from Midwest motors
	separate motor controllers for each motor, or else one for each set of three. 
	wire motors in parallel to reduce issues with current
	come up with way to disable individual motors to prevent lockup
	sensors give position data to the rover from motors?
	come up with way to determine whether rover is stuck: spikes in torque can send 
		message to navigation system because it is stuck.

## Drill Rig
	Keep it simple
	go further into depth later
	Design a new motherboard.

## Navigation
	Tried to use lidar. Look into lidar module from Japan. Calculate slopes?
	Figure out way to find out rover's orientation (potentially a compass module) 
		compasses usually get interference from rover components
		Cancel out magnetic field with naval technology?
		Use gyroscope / accelerometers (integrate with chassis)
			(noise from vibration on rover - possible steady cam - style compensation)
			integrate with voltage readings from motors to increase accuracy.
			Can track whether or not we hit a rock (spikes in acceleration)

## Arm
	Revamp inverse kin so as to permit staying in the same plane.
	Add linear actuator in elbow joint = tree linear actuators
	Using Amtel Cortex A4 micro controllers 
	Design a new motherboard 		
