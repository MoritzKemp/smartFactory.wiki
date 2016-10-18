## User story of RoCKIn@Work

### Goal

## Environment description
Environment specifications described in the  RoCKIn@Work rulebook.

### Environment specification 2.1 (Structured Environment)
The environment consist of five spatial areas:

1. a row of shelves
2. force fitting workstation
3. drilling workstation
4. a conveyor belt
5. assembly workstation

### Environment specification 2.2 (Flat Environment)
All spatial areas are located on the same level, except where specified otherwise.
There are no stairs.

### Environment specification 2.3 (Spatial Areas and Rooms)
The factory is a single, large open space; there are nor rooms separated by walls in the environment.
Spatial areas can be partially separated by dividing or protective walls or other objects present in
the factory.

### Environment specification 2.4 (Dimensions)
The precise dimensions and the arrangements of the spatial areas are not predefined,
but estimated sizes are given. The estimated sizes of the spatial areas are as follows:
workstations (assembly, drilling and force fitting) 2m x 2m, conveyor belt 1.5m x 0.5m and
shelves 5m x 0.5m. The bounding box of the environment has a minimum area of 16 square meter and
and a maximum of 100 square meter. More space is used when areas and workstations are doubled
fir teams working parallel.

### Environment specification 2.5 (Set of Shelves)
The shelves area is a set of connected shelves and each shelves has two level (upper level and
lower level). The robot can take and/or deliver objects from the shelves (through containers or 
directly onto shelves).

### Environment specification 2.6 (Force Fitting Workstation)
Force fitting workstation has a table for temporarily storing handled parts. The table
is part of the force fitting machine which is operated by a robot or human worker. On one side
is the assembly aid track to attach filled or unfilled aid trays.

### Environment Specification 2.7 (Drilling Workstation)
Drilling workstation consists of a storing area to store "file card" boxes and the drilling machine.

### Environment Specification 2.8 (Conveyor belt)
The conveyor belt transports parts from outside of the arena into the area. At the end of the conveyor 
belt, parts fall down in an exit ramp in a predefined position through  guiders where they can be taken by the
robot.

### Environment Specification 2.9 (Assembly workstation)
Assembly workstation consists of a table, where a human worker performs assembly of parts. 
The table features predefined areas where the robot can put boxes with supplies and pick up boxes with finished 
parts, that have already been processed by the worker and need to be delivered elsewhere. 

### Objects
There are 3 types of objects:
* mechanical parts that have to be recognized and manipulated
* objects in the environment that have to be recognized and manipulated
* objects in the environment that have only to be recognized

Detailed description see rulebook.

### Networked devices
Networked devices can accept request from robots
in order to do a specific task. The four networked devices are:
* Force fitting machine: can be instructed to move down and to move
up in order to do the force fitting task.
* Drilling machine: can be instructed to drill a a hole into a cover plate.
Only one instruction is done to move down and up the drilling head.
* Conveyor belt: can be instructed to start or to stop the belt. Contains 
a camera to check the quality of the cover plates.
* Quality control camera: part of the conveyor belt. Responsible for 
quality checks on cover plates.
``More questions raised``
* Central Factory Hub: a central scheduling system for assigning tasks to and 
receiving reports from robots as well as tracking the production process and scoring
of teams.


### Conclusion

* robots are confronted with static, but unknown envoronemnt.
* moving robots necessary for transport
* communication between objects and robots necessary
* Force fitting machine/drilling machine/conveyor belt always perform request, thus no agents
* Central factory hub may be an agent because it reacts on different situations and 
could be designed as an autonomous object with own goals.

## Robot specification

## Literature
[RoCKIn@Work rulebook](http://www.rockinrobotchallenge.eu/rockin_d2.1.6.pdf)