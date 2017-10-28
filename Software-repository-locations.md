In 2018 we are trying to make our repositories more modular to encourage the development of generic libraries that can be reused in other projects. This makes it a bit difficult to figure out where to put you code if you're new. Hopefully the following describes things in enough detail.


## [robocluster](https://github.com/UofSSpaceTeam/robocluster)
This is a communication library that provides easy methods for enabling processes on the rover (or any other system) to communicate to each other.

## [robocluster-manager](https://github.com/UofSSpaceTeam/robocluster-manager)
This is a process manager. You tell it what processes to run on the rover, and it will start those processes and monitor their status. It will also stop the processes when you tell it. The processes themselves are not stored here.

## [rover-processes](https://github.com/UofSSpaceTeam/rover-processes)
This is where the processes specific to the rover are kept.

## [usst-navigation](https://github.com/UofSSpaceTeam/usst-navigation)
Code for autonimous navigation algorithms for the rover.

## [rover-embedded](https://github.com/UofSSpaceTeam/rover-embedded)
This is where embedded microcontroller projects go. Primarily Arduino sketches. Libraries that are used by multiple devices should be moved to their own repository.

## [rover-os](https://github.com/UofSSpaceTeam/rover-os)
Operating system related things for the rover. Primarily for storing scripts and configuration files, but can store disk images as well.

## [rover-hardware](https://github.com/UofSSpaceTeam/rover-hardware)
This is where we keep all the schematics and pcb layouts of our electronics boards. Mostly Kicad projects.

## [USST-footprints.pretty](https://github.com/UofSSpaceTeam/USST-footprints.pretty)
This is our footprints library for Kicad. When making a PCB, add your footprints to this library, and _update everytime you work on something_.

## [Kicad-symbols](https://github.com/UofSSpaceTeam/Kicad-symbols)
This is our schematic symbols library for Kicad. Same as the footprints library, update whenever you work on stuff.

## [usst-legacy](https://github.com/UofSSpaceTeam/usst-legacy)
Old rover software. Good to look at old code once in a while to see how we did stuff in the past. Sometimes what needs to be done next was already done years ago.