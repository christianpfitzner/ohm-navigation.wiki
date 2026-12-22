[Handout as PDF](https://github.com/christianpfitzner/ohm-navigation/blob/master/docs/navigation.pdf)

**Intelligent Robotics (ASY2) · Lab 5**

# Navigation

*RRT path planning, carrot chasing and a car*

|  |  |  |  |
|---|---|---|---|
| ⏱ Duration | 180 minutes | 👥 Work in | pairs |
| 📖 Script | Cycle 5, section 5.1 | 📂 Files | `ohm_navigation/student/` |

## 1 Overview

The robot starts in the upper left room of the hall `rooms` ([fig. 1](#1-overview)) and has to reach the goal in the upper right room. It has:

- a laser scanner with 360 beams, 20 scans per second, range 8 m,
- its true pose on `/muster/truth` (localisation was the topic of labs 3 and 4),
- a map of the walls as an occupancy grid with 0.1 m cells on `/map`.

The lab has four tasks:

- **Task 1**: implement a Rapidly-exploring Random Tree (RRT) that plans a path from the robot to the goal.
- **Task 2**: write a controller that drives to a point, extend it to follow test paths with carrot chasing, and finally follow the shortened RRT path.
- **Task 3**: change the parameters of the RRT and measure what they do.
- **Task 4**: the robot becomes a car that cannot turn on the spot. Extend the RRT so that every edge is an arc the car can drive.

<img src="images/hall.png" alt="hall">

*Figure 1: The hall `rooms`, 22 m $`\times`$ 16 m, with six rooms and a corridor. The robot starts in the upper left room facing $`+x`$. The opening between the two upper left rooms is 1 m wide, the doors 1.5 m to 2 m.*

**Table 1:** Schedule.

| min | task | done when |
|---|---|---|
| 0–10 | Getting started | the simulator runs |
| 10–65 | [section 3](3-Task-1-the-RRT) The RRT | [table 2](3-Task-1-the-RRT) is filled in |
| 65–75 | break |   |
| 75–125 | [section 4](4-Task-2-follow-a-path) Follow a path | [tables 3](4-Task-2-follow-a-path#21-drive-to-a-point), [4](4-Task-2-follow-a-path#22-follow-a-path) and [5](4-Task-2-follow-a-path#23-follow-the-rrt-path) are filled in |
| 125–150 | [section 5](5-Task-3-tune-the-RRT) Tune the RRT | [tables 6](5-Task-3-tune-the-RRT) and [7](5-Task-3-tune-the-RRT) are filled in |
| 150–180 | [section 6](6-Task-4-a-car) A car | [tables 8](6-Task-4-a-car) and [9](6-Task-4-a-car) are filled in |

**Notation.**

| handout | code |  |
|---|---|---|
| $`{q_\text{rand}}`$, $`{q_\text{new}}`$ | `q_rand`, `q_new` | random sample, new node |
| $`i_\text{near}`$ | `i_near` | index of the node nearest to $`{q_\text{rand}}`$ |
| $`\varepsilon`$ | `step` | maximum edge length of the tree, m |
| $`p_\text{goal}`$ | `goal_bias` | probability that a sample is the goal |
| $`L`$ | `lookahead` | distance from the robot to the carrot, m |
| $`(x, y, \phi_r)`$ | `pose` | pose of the robot |
| $`\Delta\phi`$ | `dphi` | heading error towards the target |
| $`v`$, $`\omega`$ | `v`, `omega` | linear and angular velocity |
| $`\delta`$, $`\delta_\text{max}`$ | `delta`, `steer_max` | steering angle of the car and its limit |
| $`l`$ | `wheelbase` | distance between the axles of the car, m |

Units are metres, seconds and radians. A point is a tuple `(x, y)`, a grid cell a tuple `(row, col)`. Row 0 is the bottom edge of the hall, column 0 the left edge.
