⏱ 50 min

Task 2 has three steps. The robot first drives to a single point (2.1), then follows given test paths (2.2), and finally the path of your RRT (2.3). Each step uses the functions of the step before.

## 2.1 Drive to a point

> **▶ Running**
>
> terminal 1:
>
> ```bash
> ros2 launch ohm_navigation navigation.launch.py
> ```
>
> terminal 2:
>
> ```bash
> ros2 run ohm_navigation nav_node.py --ros-args -p task:=2 -p path:=point
> ```

> **📖 Lecture script, section 5.1.3, reaching a single goal point**
>
> With $`\phi_z`$ the direction to the goal and $`\phi_r`$ the heading of the robot, the robot has to turn by $`\Delta\phi = \phi_z - \phi_r`$.

The robot drives towards a target $`(x_t, y_t)`$ with

```math
\Delta\phi = \mathrm{wrap}\bigl(\mathrm{atan2}(y_t - y,\ x_t - x) - \phi_r\bigr), \qquad \omega = k_\text{turn}\,\Delta\phi, \qquad v = v_{max}\,\max\bigl(\cos\Delta\phi,\ 0\bigr).
```

$`\mathrm{wrap}`$ maps the angle to $`(-\pi, \pi]`$. The factor $`\cos\Delta\phi`$ slows the robot down while it is not facing the target; for $`|\Delta\phi| \ge 90^\circ`$ it turns on the spot.

> ✏️ **STUDENT 2.1** &nbsp; 📄 [`student/follow.py`, lines 21–23](https://github.com/christianpfitzner/ohm-navigation/blob/master/student/follow.py#L21-L23) &nbsp; 💡 `python3 hint.py 2.1`
>
> `follow.py`, `drive_to(pose, target, v_max, k_turn)`: `v` and `omega` from the equation above. `wrap` is given.
>
> <details><summary>Placeholder 2.1 in <code>student/follow.py</code></summary>
>
> ```python
> # TODO STUDENT 2.1
> raise NotImplementedError("STUDENT 2.1")
> return v, omega
> ```
>
> </details>

The node drives the robot to the point $`(6.5, 11.5)`$ and stops 0.15 m before it. *2D Goal Pose* in RViz sets a new point; terminal 2 prints its coordinates. Fill in [table 3](#21-drive-to-a-point).

**Table 3:** Task 2.1. Values from terminals 1 and 2; *direct* is the straight-line distance to the point.

| point | time in s | driven in m | direct in m | contacts |
|---|---|---|---|---|
| $`(6.5, 11.5)`$ |   |   |   |   |
| behind the robot: |   |   |   |   |
| in the upper middle room: |   |   |   |   |

- Why does the robot drive an arc to $`(6.5, 11.5)`$ and not a straight line? What would happen with $`v = v_{max}`$ instead of $`v_{max}\cos\Delta\phi`$?
- What happens with the point in the upper middle room? Which information does `drive_to` not use?
- Set `ros2 param set /nav k_turn 0.5` and a point behind the robot. How does the motion change?

> **👁 What you should see**
>
> <img src="images/run_point.png" alt="run_point">
>
> `path:=point`. Dashed: straight line to the point, red: driven. Terminal output (numbers vary between runs, times depend on the computer):
>
> ```text
> terminal 2:
> [nav]: plan: drive to (6.50, 11.50), 2.57 m away
> [nav]: t 6.6 s: point reached after 6.6 s
> terminal 1:
> [monitor]: t    5.1 s | driven   1.84 m | nearest echo 1.30 m | contacts 0 | goal  0.78 m
> [monitor]: GOAL after 6.6 s: driven 2.52 m, path 2.57 m, nearest echo 1.00 m, contacts 0
> ```

## 2.2 Follow a path

> **▶ Running**
>
> terminal 1:
>
> ```bash
> ros2 launch ohm_navigation navigation.launch.py
> ```
>
> terminal 2:
>
> ```bash
> ros2 run ohm_navigation nav_node.py --ros-args -p task:=2 -p path:=square
> ```

> **📖 Lecture script, section 5.1.3, following a trajectory, figure 5.11**
>
> For carrot chasing the robot always drives towards a point a short distance ahead on the path, the carrot. The carrot moves on before the robot reaches it.

The node resamples the path with one point every 5 cm (`resample`, given). The controller keeps two indices into this list: *closest*, the point nearest to the robot, and *carrot*, the first point at least $`L`$ away from the robot. The robot drives to the carrot with your `drive_to`. The closest point is searched only in a window of 40 points (2 m) starting at the previous one.

> **Pseudo code: carrot**
>
> <img src="images/inline7.png" alt="pseudo code">

> ✏️ **STUDENT 2.2** &nbsp; 📄 [`student/follow.py`, lines 34–35](https://github.com/christianpfitzner/ohm-navigation/blob/master/student/follow.py#L34-L35) &nbsp; 💡 `python3 hint.py 2.2`
>
> `follow.py`, `carrot(path, pose, lookahead, index)`: `window` is given. `min(window, key=lambda i: ...)` returns the $`i`$ in the window with the smallest value of `...`.
>
> <details><summary>Placeholder 2.2 in <code>student/follow.py</code></summary>
>
> ```python
> # TODO STUDENT 2.2
> raise NotImplementedError("STUDENT 2.2")
> ```
>
> </details>

The node has three test paths in the upper left room: `sine`, `square` and `eight` (`ohm_navigation/shapes.py`). All start at the spawn point of the robot. If the robot is somewhere else, the path begins with a straight line from the robot to its start. Square and eight end where they start. At the end of the path terminal 2 prints the time and the mean and maximum distance of the robot to the path.

Change the path and the lookahead while the node runs; each change starts the path again:

```bash
ros2 param set /nav lookahead 1.0
```

```bash
ros2 param set /nav path eight
```

Fill in [table 4](#22-follow-a-path).

**Table 4:** Task 2.2. Values from terminals 1 and 2; mean and max distance of the robot to the path.

| `path` | `lookahead` | time in s | mean in m | max in m | contacts |
|---|---|---|---|---|---|
| `square` | 0.2 |   |   |   |   |
| `square` | 0.5 |   |   |   |   |
| `square` | 1.0 |   |   |   |   |
| `eight` | 0.5 |   |   |   |   |
| `eight` | 1.0 |   |   |   |   |
| `sine` | 0.5 |   |   |   |   |

- Square: what does the robot do at the corners with lookahead 0.2 and with 1.0? Which lookahead gives the smallest distance to the path, which the shortest time?
- Try lookahead 2.0 on the square. Why does the robot not reach the end? Compare $`L`$ with the size of the square.
- The eight crosses itself. Why does the closest point not jump to the other branch at the crossing?
- The eight is longer than the square and curved everywhere. Why is the distance to the path still smaller than on the square?

> **👁 What you should see**
>
> <img src="images/run_shapes.png" alt="run_shapes">
>
> Lookahead 0.5. Green: test path, red: driven. Terminal output (numbers vary between runs, times depend on the computer):
>
> ```text
> terminal 2, path:=sine:
> [nav]: plan: sine, 5.56 m
> [nav]: t 14.1 s: end of the path after 14.1 s, distance to the path mean 0.03 m, max 0.08 m
> terminal 2, path:=square:
> [nav]: plan: square, 10.00 m
> [nav]: t 23.8 s: end of the path after 23.8 s, distance to the path mean 0.03 m, max 0.14 m
> terminal 2, path:=eight:
> [nav]: plan: eight, 10.97 m
> [nav]: t 27.7 s: end of the path after 27.7 s, distance to the path mean 0.02 m, max 0.06 m
> ```

## 2.3 Follow the RRT path

> **▶ Running**
>
> terminal 1:
>
> ```bash
> ros2 launch ohm_navigation navigation.launch.py
> ```
>
> terminal 2:
>
> ```bash
> ros2 run ohm_navigation nav_node.py --ros-args -p task:=2 -p seed:=1
> ```

The RRT path consists of short random edges and zigzags. The shortcut removes the detours: from the current point, the next point of the short path is the farthest later point that can be reached in a straight line. The node uses your `collision_free` from task 1 as the function `visible`.

> **Pseudo code: shortcut**
>
> <img src="images/inline8.png" alt="pseudo code">

> ✏️ **STUDENT 2.3** &nbsp; 📄 [`student/follow.py`, lines 44–46](https://github.com/christianpfitzner/ohm-navigation/blob/master/student/follow.py#L44-L46) &nbsp; 💡 `python3 hint.py 2.3`
>
> `follow.py`, `shortcut(path, visible)`: the two loops. $`p_{i+1}`$ needs no check because it is connected to $`p_i`$ by a tree edge.
>
> <details><summary>Placeholder 2.3 in <code>student/follow.py</code></summary>
>
> ```python
> # TODO STUDENT 2.3
> raise NotImplementedError("STUDENT 2.3")
> return out
> ```
>
> </details>

`path:=rrt` is the default. Restart terminal 1 so that the robot is at its spawn point, then run the node with `-p seed:=1`. The robot should reach the goal without wall contacts. Restart terminal 1 again and run the node with `-p shortcut:=false`, which drives the unshortened RRT path. If the RRT does not reach the goal, the node grows a new tree after 2 s, up to five times.

**Table 5:** Task 2.3 with `seed:=1`. Values from terminals 1 and 2.

|  | time in s | driven in m | path in m | nearest echo | contacts |
|---|---|---|---|---|---|
| defaults |   |   |   |   |   |
| `shortcut:=false` |   |   |   |   |   |

- How much shorter is the path after the shortcut? Why can the shortcut not turn a path through the doors into one through the opening?
- Without the shortcut the robot drives less than the length of the path. Where does it leave the path, and what checks that it stays clear of the walls there?
- With the shortcut the nearest echo is smaller. Why does the shortened path pass closer to the walls?

> **👁 What you should see**
>
> <img src="images/run_follow.png" alt="run_follow">
>
> `-p seed:=1`. Amber: RRT path, green: after the shortcut, red: driven. Terminal output (numbers vary between runs, times depend on the computer):
>
> ```text
> terminal 2:
> [nav]: plan: RRT 2093 iterations, 775 nodes, path 31.22 m (65 points), shortcut 25.04 m (7 points), 105 ms
> [nav]: t 61.4 s: end of the path after 61.4 s, distance to the path mean 0.02 m, max 0.15 m
> terminal 1:
> [monitor]: t   10.1 s | driven   3.94 m | nearest echo 0.33 m | contacts 0 | goal 10.95 m
> [monitor]: t   20.1 s | driven   7.88 m | nearest echo 0.33 m | contacts 0 | goal  8.59 m
> [monitor]: t   30.1 s | driven  11.63 m | nearest echo 0.33 m | contacts 0 | goal  9.55 m
> [monitor]: t   40.1 s | driven  15.63 m | nearest echo 0.33 m | contacts 0 | goal  6.68 m
> [monitor]: t   50.1 s | driven  19.50 m | nearest echo 0.33 m | contacts 0 | goal  4.09 m
> [monitor]: t   60.1 s | driven  23.45 m | nearest echo 0.33 m | contacts 0 | goal  0.68 m
> [monitor]: GOAL after 61.4 s: driven 24.05 m, path 25.04 m, nearest echo 0.33 m, contacts 0
> ```

> **✅ Checkpoint**
>
> `python3 check.py 2` passes, [tables 3](#21-drive-to-a-point), [4](#22-follow-a-path) and [5](#23-follow-the-rrt-path) are filled in.
