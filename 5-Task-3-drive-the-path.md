⏱ 45 min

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
> ros2 run ohm_navigation nav_node.py --ros-args -p task:=3
> ```
>
> then terminal 1 with:
>
> ```bash
> ros2 run ohm_navigation nav_node.py --ros-args blocked:=true
> ```

> **📖 Lecture script, section 5.1.3, reaching a single goal point and following a trajectory, figure 5.11**
>
> The direction to the goal $`\phi_z`$, the heading of the robot $`\phi_r`$: $`\Delta\phi = \phi_z - \phi_r`$ is the turn the robot has to make. Carrot chasing: the robot always drives towards a point a little ahead on the path, the carrot; before it gets there, the next one is chosen.

The node picks the carrot: the first point of the path at least `lookahead` = 0.3 m from the robot. You drive towards it:

```math
\Delta\phi = \mathrm{wrap}\bigl(\mathrm{atan2}(y_c - y,\ x_c - x) - \phi_r\bigr), \qquad \omega = k_\text{turn}\,\Delta\phi, \qquad v = v_{max}\,\max\bigl(\cos\Delta\phi,\ 0\bigr).
```

$`\mathrm{wrap}`$ brings the angle into $`(-\pi, \pi]`$. The node also takes the smaller of this $`v`$ and the $`v`$ of your reactive (5.2): it never drives faster than the free way ahead allows.

> ✏️ **STUDENT 3.1** &nbsp; 📄 [`student/follow.py`, lines 35–39](https://github.com/christianpfitzner/ohm-navigation/blob/master/student/follow.py#L35-L39) &nbsp; 💡 `python3 hint.py 3.1`
>
> `follow.py`, `drive_to(pose, target, v_max, k_turn)`: `v` and `omega` after the equation above.
>
> <details><summary>Placeholder 3.1 in <code>student/follow.py</code></summary>
>
> ```python
> # delta_phi = phi_z - phi_r: the direction to the target (math.atan2) minus the heading, wrapped into
> # (-pi, pi] with wrap(); omega = k_turn * delta_phi; v = v_max * cos(delta_phi), never below 0
> # TODO STUDENT 3.1
> raise NotImplementedError("STUDENT 3.1")
> return v, omega
> ```
>
> </details>

Run it. The robot should drive to the goal without a contact.

**The map is wrong.** Stop terminal 1 and start it again with a pallet the map does not know:

```bash
ros2 launch ohm_navigation navigation.launch.py blocked:=true
```

The path leads through the door it blocks. The node now writes every echo of the scan into the grid that no wall of the map explains, grows those cells by the radius, and plans again when the rest of the path runs through one of them. For that it needs the echoes as points in the hall.

> ✏️ **STUDENT 3.2** &nbsp; 📄 [`student/follow.py`, lines 51–54](https://github.com/christianpfitzner/ohm-navigation/blob/master/student/follow.py#L51-L54) &nbsp; 💡 `python3 hint.py 3.2`
>
> `follow.py`, `scan_points(pose, angles, ranges, range_max)`: $`x + r_i\cos(\phi_r + \phi_i)`$ and $`y + r_i\sin(\phi_r + \phi_i)`$ for all beams with an echo.
>
> <details><summary>Placeholder 3.2 in <code>student/follow.py</code></summary>
>
> ```python
> # one line each for the x and the y of all hits in the hall: the angle of beam i in the hall is phi + phi_i
> # TODO STUDENT 3.2
> raise NotImplementedError("STUDENT 3.2")
> return np.column_stack((px, py))
> ```
>
> </details>

Fill in table 4.

**Table 4:** Task 3, from the start to the goal. Fill in from terminals 1 and 2.

|  | time in s | driven in m | planned in m | new plans | nearest echo |
|---|---|---|---|---|---|
| no pallet |   |   |   |   |   |
| `blocked:=true` |   |   |   |   |   |

- Why is the path driven a little shorter than the path planned, without the pallet?
- With the pallet: when does the robot see it first? Why does it plan again and again, and not only once?
- The new path first leads round the pallet through the same door. Why? What does the planner assume about cells it has never seen?
- What would the robot do if someone took the pallet away after it had turned round?

> **👁 What you should see**
>
> <img src="images/run_follow.png" alt="run_follow">
>
> Without the pallet. Green: the path, red: driven. Terminals 2 and 1 (the numbers change from run to run, the ms with the computer):
>
> ```text
> terminal 2:
> [nav]: plan: Dijkstra 195 cells, 22.09 m, 15790 cells closed, 66 ms
> [nav]: t 61.7 s: goal reached
> terminal 1:
> [monitor]: t   10.1 s | driven   3.59 m | nearest echo 0.40 m | contacts 0 | goal 11.34 m
> [monitor]: t   20.1 s | driven   7.52 m | nearest echo 0.40 m | contacts 0 | goal 10.26 m
> [monitor]: t   30.1 s | driven  10.88 m | nearest echo 0.39 m | contacts 0 | goal  8.67 m
> [monitor]: t   40.1 s | driven  13.63 m | nearest echo 0.39 m | contacts 0 | goal  6.84 m
> [monitor]: t   50.1 s | driven  17.19 m | nearest echo 0.39 m | contacts 0 | goal  4.33 m
> [monitor]: t   60.1 s | driven  21.10 m | nearest echo 0.39 m | contacts 0 | goal  0.80 m
> [monitor]: GOAL after 61.7 s: driven 21.82 m, planned 22.09 m, 0 new plans, nearest echo 0.39 m, contacts 0
> ```

> **👁 What you should see**
>
> <img src="images/run_blocked.png" alt="run_blocked">
>
> `blocked:=true`. Amber: the pallet, violet: what the laser wrote into the grid; dashed: the first plan, solid: the last. Terminals 2 and 1 (the numbers change from run to run, the ms with the computer):
>
> ```text
> terminal 2:
> [nav]: plan: Dijkstra 195 cells, 22.09 m, 15790 cells closed, 65 ms
> [nav]: t 7.7 s: obstacle on the path, plan 2: Dijkstra 172 cells, 19.42 m, 15715 cells closed, 68 ms
> [nav]: t 7.8 s: obstacle on the path, plan 3: Dijkstra 173 cells, 19.48 m, 15709 cells closed, 63 ms
> [nav]: t 7.9 s: obstacle on the path, plan 4: Dijkstra 174 cells, 19.50 m, 15689 cells closed, 64 ms
> [nav]: ... (14 more new plans)
> [nav]: t 65.6 s: obstacle on the path, plan 19: Dijkstra 155 cells, 16.31 m, 14430 cells closed, 59 ms
> [nav]: t 110.0 s: goal reached
> terminal 1:
> [monitor]: t   10.1 s | driven   3.42 m | nearest echo 0.41 m | contacts 0 | goal 11.33 m
> [monitor]: t   20.1 s | driven   6.99 m | nearest echo 0.41 m | contacts 0 | goal  8.86 m
> [monitor]: t   30.1 s | driven  10.55 m | nearest echo 0.41 m | contacts 0 | goal 11.44 m
> [monitor]: t   40.1 s | driven  14.23 m | nearest echo 0.37 m | contacts 0 | goal 14.49 m
> [monitor]: t   50.1 s | driven  18.03 m | nearest echo 0.37 m | contacts 0 | goal 16.98 m
> [monitor]: t   60.1 s | driven  20.86 m | nearest echo 0.37 m | contacts 0 | goal 14.41 m
> [monitor]: t   70.1 s | driven  23.61 m | nearest echo 0.37 m | contacts 0 | goal 11.93 m
> [monitor]: t   80.1 s | driven  27.14 m | nearest echo 0.37 m | contacts 0 | goal  9.06 m
> [monitor]: t   90.1 s | driven  30.71 m | nearest echo 0.37 m | contacts 0 | goal  6.72 m
> [monitor]: t  100.1 s | driven  34.60 m | nearest echo 0.37 m | contacts 0 | goal  3.73 m
> [monitor]: GOAL after 110.0 s: driven 38.54 m, planned 16.31 m, 18 new plans, nearest echo 0.37 m, contacts 0
> ```

> **✅ Checkpoint**
>
> `python3 check.py 3` passes. The global plan knows the walls, the laser knows what is in the way now: together the robot gets round an obstacle that is on no map.
