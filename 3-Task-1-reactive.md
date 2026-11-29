⏱ 40 min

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
> ros2 run ohm_navigation nav_node.py --ros-args -p task:=1
> ```

The simplest navigation: the scan goes straight to the command. Weigh every beam by how far ahead it points and by how free it is, and drive in the direction of the weighted sum.

> **📖 Lecture script, section 5.1.2, reactive obstacle avoidance, (5.1), (5.2) and figure 5.6**
>
> ```math
> f_1(\phi_i) = \tfrac12\bigl(\cos(2\phi_i) + 1\bigr), \qquad f_2(r_i) = 1 - \frac{1}{1 + e^{-5 r_i + 5}}, \qquad v = v_{max} \cdot \frac{d}{d_{max}} \quad (d < d_{max})
> ```
>
> $`f_1`$ is 1 straight ahead and 0 at $`\pm90^\circ`$. $`f_2`$ is about 1 for an obstacle at the robot, 0.5 at 1 m, about 0 from 2 m on. $`d`$ is the distance to the nearest obstacle in the direction of travel.

$`f_2`$ says how close an obstacle is; $`1 - f_2`$ how free the beam is. The node weighs each beam with $`w_i = f_1(\phi_i)\,(1 - f_2(r_i))`$, so the sum points to the free space ahead:

```math
\alpha = \mathrm{atan2}\Bigl(\sum_i \sin(\phi_i)\, w_i,\ \sum_i \cos(\phi_i)\, w_i\Bigr), \qquad \omega = k_\text{turn}\, \alpha .
```

Beams behind the robot ($`|\phi_i| > 90^\circ`$) get $`f_1 = 0`$.

> ✏️ **STUDENT 1.1** &nbsp; 📄 [`student/reactive.py`, lines 30–34](https://github.com/christianpfitzner/ohm-navigation/blob/master/student/reactive.py#L30-L34) &nbsp; 💡 `python3 hint.py 1.1`
>
> `reactive.py`, `weights(angles, ranges)`: the arrays `f1` and `f2`, one value per beam.
>
> <details><summary>Placeholder 1.1 in <code>student/reactive.py</code></summary>
>
> ```python
> # f1 = (cos(2 phi) + 1) / 2, and 0 where |phi| > pi/2 (np.where(condition, a, b));
> # f2 = 1 - 1 / (1 + e^(-5 r + 5))
> # TODO STUDENT 1.1
> raise NotImplementedError("STUDENT 1.1")
> return f1, f2
> ```
>
> </details>

> ✏️ **STUDENT 1.2** &nbsp; 📄 [`student/reactive.py`, lines 47–53](https://github.com/christianpfitzner/ohm-navigation/blob/master/student/reactive.py#L47-L53) &nbsp; 💡 `python3 hint.py 1.2`
>
> `reactive.py`, `steer(...)`: `alpha` from the two weighted sums; `d` the smallest range of the beams within $`\pm30^\circ`$ ahead minus the robot's radius 0.21 m; `v` after (5.2), at most $`v_{max}`$, never below 0. The goal term `gx`, `gy` is 0 for now.
>
> <details><summary>Placeholder 1.2 in <code>student/reactive.py</code></summary>
>
> ```python
> # alpha: atan2 of the weighted sums of sin(phi_i) and cos(phi_i), with the weight `free` of every beam;
> # the goal is one more beam: add gy to the sine sum and gx to the cosine sum.
> # d: the smallest range of the beams `ahead`, minus ROBOT_RADIUS (the free way in front of the robot);
> # v = v_max * d / d_max while d < d_max, else v_max; never below 0
> # TODO STUDENT 1.2
> raise NotImplementedError("STUDENT 1.2")
> return alpha, v
> ```
>
> </details>

**First run.** No goal: the robot only avoids. Let it drive for two minutes.

**Second run.** Now the goal pulls. It counts as one more beam towards the goal with the weight `goal_weight` (a free beam straight ahead has the weight 1, there are 180 beams ahead):

```bash
ros2 run ohm_navigation nav_node.py --ros-args -p task:=1 -p goal_weight:=10.0
```

Then try `goal_weight:=30.0`. Fill in table 2.

**Table 2:** Reactive, one minute each. Fill in.

| `goal_weight` | driven in m | nearest echo in m | contacts | where it ends up |
|---|---|---|---|---|
| 0 |   |   |   |   |
| 10 |   |   |   |   |
| 30 |   |   |   |   |

- Without a goal: which rooms does the robot visit in two minutes? Why does it not leave them?
- With the goal: where does the robot stop? Why does it stop there, although the goal is only a few metres away? Which method of the script has the same problem?
- A wall stands exactly perpendicular in front of the robot, nothing else is near. What are $`\alpha`$ and $`v`$ when the robot gets close? What does the robot do?

> **👁 What you should see**
>
> <img src="images/run_wander.png" alt="run_wander">
>
> No goal, two minutes, red the path. Red dot: start, green: goal. Terminals 2 and 1 (the numbers change from run to run, the ms with the computer):
>
> ```text
> terminal 2:
> [nav]: task 1 reactive: v_max 0.4 m/s, d_max 1.0 m, k_turn 1.5
> terminal 1:
> [monitor]: t   10.1 s | driven   2.85 m | nearest echo 0.31 m | contacts 0 | goal 11.97 m
> [monitor]: t   20.1 s | driven   6.85 m | nearest echo 0.31 m | contacts 0 | goal  8.21 m
> [monitor]: t   30.1 s | driven  10.22 m | nearest echo 0.31 m | contacts 0 | goal  6.80 m
> [monitor]: t   40.1 s | driven  13.68 m | nearest echo 0.31 m | contacts 0 | goal  9.65 m
> [monitor]: t   50.1 s | driven  17.07 m | nearest echo 0.31 m | contacts 0 | goal 11.33 m
> [monitor]: t   60.1 s | driven  20.68 m | nearest echo 0.31 m | contacts 0 | goal  9.90 m
> [monitor]: t   70.1 s | driven  24.49 m | nearest echo 0.31 m | contacts 0 | goal  6.21 m
> [monitor]: t   80.1 s | driven  28.02 m | nearest echo 0.31 m | contacts 0 | goal  7.26 m
> [monitor]: t   90.1 s | driven  31.30 m | nearest echo 0.31 m | contacts 0 | goal 10.23 m
> [monitor]: t  100.1 s | driven  34.82 m | nearest echo 0.31 m | contacts 0 | goal 11.21 m
> [monitor]: t  110.1 s | driven  38.37 m | nearest echo 0.31 m | contacts 0 | goal  9.86 m
> [monitor]: t  120.1 s | driven  42.19 m | nearest echo 0.31 m | contacts 0 | goal  6.16 m
> ```

> **👁 What you should see**
>
> <img src="images/run_goal.png" alt="run_goal">
>
> `goal_weight:=10.0`, one minute. Terminals 2 and 1 (the numbers change from run to run, the ms with the computer):
>
> ```text
> terminal 2:
> [nav]: task 1 reactive: v_max 0.4 m/s, d_max 1.0 m, k_turn 1.5, goal_weight 10.0 towards (19.75, 13.75)
> terminal 1:
> [monitor]: t    5.1 s | driven   1.64 m | nearest echo 0.59 m | contacts 0 | goal 12.86 m
> [monitor]: t   10.1 s | driven   2.94 m | nearest echo 0.20 m | contacts 0 | goal 11.78 m
> [monitor]: t   15.1 s | driven   4.94 m | nearest echo 0.20 m | contacts 0 | goal  9.84 m
> [monitor]: t   20.1 s | driven   6.94 m | nearest echo 0.20 m | contacts 0 | goal  7.85 m
> [monitor]: t   25.1 s | driven   8.76 m | nearest echo 0.20 m | contacts 0 | goal  6.03 m
> [monitor]: t   30.1 s | driven   9.49 m | nearest echo 0.20 m | contacts 0 | goal  5.62 m
> [monitor]: t   35.1 s | driven  10.92 m | nearest echo 0.20 m | contacts 0 | goal  5.85 m
> [monitor]: t   40.1 s | driven  11.23 m | nearest echo 0.20 m | contacts 0 | goal  5.66 m
> [monitor]: t   45.1 s | driven  12.15 m | nearest echo 0.20 m | contacts 0 | goal  5.66 m
> [monitor]: t   50.1 s | driven  14.15 m | nearest echo 0.20 m | contacts 0 | goal  6.11 m
> [monitor]: t   55.1 s | driven  16.00 m | nearest echo 0.20 m | contacts 0 | goal  6.80 m
> [monitor]: t   60.1 s | driven  16.81 m | nearest echo 0.20 m | contacts 0 | goal  6.94 m
> ```

> **✅ Checkpoint**
>
> `python3 check.py 1` passes. Reactive navigation avoids the walls, but it has no memory and no map: it does not get through a wall that lies between it and the goal.
