## Manual Testing - RoboRally, Staring Horse version.

### Manual tests for visual elements

Prerequisite for all tests:
* Select Debug mode on the main menu and difficulty level; easy, medium or hard. With the map selector on the main menu, select Test_Map.tmx, then press New Game. You are the orange robot, the blue robot is an AI player.

**Quit and Full Screen test**
* Press Q to quit game
* Press F for full screen

**Conveyor, gear, flag tests**

Test steps:
* Using arrow keys to move around, visit the following tiles to check their behaviour; conveyor tiles, gear tiles and flag tiles. Press space key to simulate end of program card action to see behaviour.   

Expected behaviour:
* Conveyors: Yellow conveyor should move robot one tile in the direction the conveyor arrows are facing. Blue express conveyors should move robot 2 tiles. Corners and junctions should rotate robot 90 degrees in the arrows' direction.

* Flag: For each flag visited, in the correct order, the robots' flag counter (text area below the map) should increase by 1. The last flag the robot visited will be its respawn point if it falls in a hole or outside the map, as well as increasing its HP by 1 if HP is below 10.

* Gear: Red gears should rotate robot 90 degrees to the left, green gears 90 degrees to the right.

**Hole test**

Test steps:
* Use arrow keys to move the robot onto a hole tile. 

Expected behaviour:
* Hole: When moving onto a hole tile the life counter (in text area below the map) should decrease by 1, and the robot should respawn either on a respawn-point or if the robot has visited a flag, the last flag visited should be its respawn-point.

**Robot laser and Wall laser test**

Test steps:
* Robot laser: Using the arrow keys, position your robot 8 tiles away in front of AI robot and pick 5 cards, e.g. turn left and turn right, move one, move two and u-turn to ensure you stay in front of the AI long enough to be hit by the laser.
* Robot laser: It is also possible to move in front of the AI robot using the arrow keys, and then press space to show behaviour. This will however not show the laser beam, but is a quicker way of testing the behaviour. 

* Wall laser: Using the arrow keys, move in front of a wall laser, robot facing the laser. Pick 5 cards, e.g. turn left, turn right, move one, back up, u-turn to ensure you stay in front of the laser long enough to be hit by the laser.  

Expected behaviour:
* Laser: When robot is hit by laser, HP is reduced by 1 for each hit.

**Wrench test**

Test steps:
* After getting damage from laser test, use arrow keys to move onto a wrench tile. Press space to see wrench behaviour.

Expected behaviour:
* Wrench: Should increase HP by 1, if HP is less than 10.


**Wall test**

Test steps:
* Use arrow keys to move towards the different types of wall tiles.

Expected behaviour:
* Walls: All walls should stop robots (and lasers) from all sides from moving past them. 

**Pushing robots test**

Test step:
* Use arrow keys to move your robot towards the AI robot to push it.

Expected behaviour:
* Pushing: Should move robots in front of the robot pushing. If walls are hit pushing is not possible. Robots can be pushed outside of the board and in holes.  