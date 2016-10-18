## User story of RoCKIn@Work
There is a factory trying to optimize his production process to meet the increasing demands
of their customers. The factory is specialized in production of small- to medium-sized lots of 
mechanical parts and assembled mechatronic products. Furthermore, the production line integrates incoming
shipments of damaged or unwanted products and raw material. The factories operation is dynamic; each customer 
order is unique.
The factory plans to utilize mobile robots to assist workers in complex tasks such as assembly processes,
quality control, order handling and logistics.  They operate machines, transport items and assist workers 
in manual operations. This connection of human and mobile robot assistants optimizes the whole production 
by combining human versatility and robotic accuracy and reliability.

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

## Tasks robots have to perform

### Prepare Assembly Aid Tray for Force Fitting
The robots task is to collect bearing boxes from stock and insert them into specialized 
aid trays. Once the assembly aid tray is filled with the bearing boxes these aid trays
are loaded to a force fitting machine, where bearings are force fitted into bearing boxes.
After the bearing boxes of the assembly aid tray are force fitted, the robots needs to do a
final examination before delivering the final product. By scanning the identifiers as part
of the tasks, the robot ensures tracking of the production process and the parts belonging 
to a particular product itself. 

### Plate Drilling
The cover plate of the bearing box has eight holes for connecting the motor with the bearing box
and the four central holes needed to have a cone sink. There are two possible defects of a cover plate 
which need to be accommodated in this task.
The first case is where the supplier forgot to drill one of the cone sinks which results in a faulty 
cover plate. The faulty cover plate can be corrected by drilling the cone sink with the drilling machine available 
in the factory. The second case is where the cover plate is unusable and needs to be returned to the supplier
for replacement.
The robot has to pick up the incoming cover plates and process cover plate based on its type accordingly.
The robot performs the task with two networked devices in the factory. The first networked device is the triggered
conveyor belt or TCB which is a composite if the quality control camera and the conveyor belt. The TCB
is responsible for delivering the cover plate and detecting the type of the cover plate being delivered. The 
second device is the drilling machine which is operated by the robot to drill a cone sink to the faulty 
cover plate.

### Fill a Box with Parts for Manual Assembly
The robot must compose boxes with part for the manual, final assembly of the drive axle.
The boxes have not special subdivisions; they only can have a foam material at the bottom 
to guarantee safe transport. Therefore, the robot has to plan the order of collecting the parts to arrange
the next to each other.

## Conclusion

* robots are confronted with static, (?but unknown?) environment.
* moving robots necessary for transport
* communication between some objects (drilling machine ...) and robots necessary
* Force fitting machine/drilling machine/conveyor belt always perform request, thus no agents
* Central factory hub may be an agent because it reacts on different situations and 
could be designed as an autonomous object with own goals.
* no autonomous decisions about production process
* autonomous decision only if unexpected failure occurs?
 

## Literature
[RoCKIn@Work rulebook](http://www.rockinrobotchallenge.eu/rockin_d2.1.6.pdf)