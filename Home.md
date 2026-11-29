[Handout as PDF](https://github.com/christianpfitzner/ohm-navigation/blob/master/docs/navigation.pdf)

**Intelligent Robotics (ASY2) · Lab 5**

# Navigation

*From the scan to the goal: first reactive, then with a plan*

|  |  |  |  |
|---|---|---|---|
| ⏱ Duration | 180 minutes | 👥 Work in | pairs |
| 📖 Script | Cycle 5, section 5.1 | 📂 Files | `ohm_navigation/student/` |

## 1 Overview

The robot stands in the upper left room of the hall `rooms` ([fig. 1](#1-overview)). It has to get to the goal in the upper right room. There is no straight way: walls and doors are in between.

- **Laser scanner**: 20 scans per second, 360 beams, up to 8 m.
- **Pose**: the true pose of the robot, `/muster/truth`. Where the robot is was the question of labs 3 and 4; here it is given.
- **Map**: the walls of the hall as an occupancy grid, cells of 0.1 m, on `/map`.

Three ways to get there:

- **Task 1**, reactive: every scan goes straight to a velocity command. No map, no memory.
- **Task 2**, global: Dijkstra's algorithm finds the shortest path through the map.
- **Task 3**, both: the robot drives the path, and the laser watches for what the map does not know.

<img src="images/hall.png" alt="hall">

*Figure 1: The hall `rooms` of the simulator from above, 22 m $`\times`$ 16 m: six rooms and a corridor. Dark: walls. The robot starts in the upper left room, heading $`+x`$. The opening between the two upper left rooms is 1 m wide, the doors 1.5 to 2 m. In task 3 a pallet the map does not know stands in front of the door of the upper middle room (dashed).*

**Table 1:** Schedule.

| min | task | done when |
|---|---|---|
| 0–10 | Getting started | the simulator runs |
| 10–50 | [section 3](3-Task-1-reactive) Reactive | [table 2](3-Task-1-reactive) is filled in |
| 50–110 | [section 4](4-Task-2-Dijkstra-on-the-grid) Dijkstra on the grid | [table 3](4-Task-2-Dijkstra-on-the-grid) is filled in |
| 110–120 | break |   |
| 120–165 | [section 5](5-Task-3-drive-the-path) Drive the path | [table 4](5-Task-3-drive-the-path) is filled in |
| 165–180 | [section 6](6-Extra-task-A) Extra task: A\* | if time is left |

**Notation** as in the script. In the code the names are short:

| script | code |  |
|---|---|---|
| $`\phi_i`$, $`r_i`$ | `angles`, `ranges` | angle and range of beam $`i`$, 0 = straight ahead, left positive |
| $`f_1`$, $`f_2`$ | `f1`, `f2` | the two weighting functions |
| $`\alpha`$, $`v`$, $`\omega`$ | `alpha`, `v`, `omega` | direction to drive, speed, turn rate |
| $`c`$ | `cost` | the cost of the cheapest way from the start to a cell, in m |
| predecessor | `parent` | the cell before a cell on that way |
| $`(x, y, \phi_r)`$ | `pose` | the pose of the robot in the hall |

Everything is in metres, seconds and radians. A cell of the grid is a pair `(row, col)`; row 0 is the bottom of the hall, column 0 its left edge.
