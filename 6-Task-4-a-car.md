⏱ 30 min

> **▶ Running**
>
> terminal 1:
>
> ```bash
> ros2 launch ohm_navigation navigation.launch.py car:=true
> ```
>
> terminal 2:
>
> ```bash
> ros2 run ohm_navigation nav_node.py --ros-args -p task:=1 -p path:=car -p seed:=1
> ```

With `car:=true` the simulator replaces the mecanum robot by a small car with Ackermann steering: the rear wheels drive, the front wheels steer. The wheelbase is $`l = 0.4`$ m, the steering angle is limited to $`\delta_\text{max} = 30^\circ`$. The car cannot move sideways or turn on the spot. The node detects the car and drives it at the constant speed $`v_{max}`$ with $`|\omega| \le v_{max} \tan\delta_\text{max} / l`$.

**Bicycle model.** The two wheels of each axle are combined into one (fig. 4). The pose $`(x, y, \phi)`$ is the centre of the rear axle. A short distance $`\Delta s`$ with the steering angle $`\delta`$ changes the pose by

```math
\Delta x = \Delta s \cos\phi, \qquad \Delta y = \Delta s \sin\phi, \qquad \Delta\phi = \Delta s \, \frac{\tan\delta}{l}.
```

With a constant $`\delta`$ the car drives on a circle of radius $`R = l / \tan\delta`$. The smallest radius of this car is $`R_\text{min} = 0.4\,\text{m} / \tan 30^\circ = 0.69`$ m.

<img src="images/inline9.png" alt="figure">

*Figure 4: Bicycle model. The car turns about a point on the line of the rear axle; the line from this point to the front wheel is perpendicular to the wheel.*

**An RRT for the car.** The edges of the RRT of task 1 are straight lines that meet at corners, and the car cannot drive a corner. The car RRT grows its tree with motions of the car instead: a node is a pose $`(x, y, \phi)`$, an edge is an arc of length $`\varepsilon`$ with a constant steering angle. Planning with the motion model of the vehicle is called kinodynamic planning (S. M. LaValle and J. J. Kuffner, *Randomized kinodynamic planning*, International Journal of Robotics Research 20(5), 2001). `rrt` in `car.py` is the loop of task 1 with three changes; only `arc` and `steer` are yours:

1. `nearest`: a node that faces away from $`{q_\text{rand}}`$ cannot drive towards it. The nearest node is the one with the smallest $`{\lVert \text{node} - {q_\text{rand}} \rVert} + w_\phi\,|\Delta\phi|`$, where $`\Delta\phi`$ is the angle between its heading and the direction to $`{q_\text{rand}}`$, and $`w_\phi`$ is `heading_weight`, 0.5 m/rad.
2. `steer`: from the nearest node the car drives five arcs with the steering angles $`-\delta_\text{max}`$, $`-\delta_\text{max}/2`$, 0, $`\delta_\text{max}/2`$ and $`\delta_\text{max}`$. The arc that ends closest to $`{q_\text{rand}}`$ becomes the new edge (fig. 5).
3. The goal is reached when a node is within 0.3 m of it, because an arc almost never ends exactly at the goal.

The collision check calls your `collision_free` between consecutive poses of the arc. The path is the sequence of arcs from the start to the goal, without a shortcut.

<img src="images/inline10.png" alt="figure">

*Figure 5: `steer` of the car RRT: five arcs of length $`\varepsilon`$ from the node. The arc that ends closest to $`{q_\text{rand}}`$ is the new edge (red), its end the new node.*

> **Pseudo code: arc**
>
> <img src="images/inline11.png" alt="pseudo code">

> ✏️ **STUDENT 4.1** &nbsp; 📄 [`student/car.py`, lines 52–54](https://github.com/christianpfitzner/ohm-navigation/blob/master/student/car.py#L52-L54) &nbsp; 💡 `python3 hint.py 4.1`
>
> `car.py`, `arc(q, delta, length, wheelbase)`: `n`, `ds` and `out` are given. Change $`\phi`$ after $`x`$ and $`y`$, as in the pseudo code.
>
> <details><summary>Placeholder 4.1 in <code>student/car.py</code></summary>
>
> ```python
> # TODO STUDENT 4.1
> raise NotImplementedError("STUDENT 4.1")
> return out
> ```
>
> </details>

> **Pseudo code: steer of the car**
>
> <img src="images/inline12.png" alt="pseudo code">

> ✏️ **STUDENT 4.2** &nbsp; 📄 [`student/car.py`, lines 60–61](https://github.com/christianpfitzner/ohm-navigation/blob/master/student/car.py#L60-L61) &nbsp; 💡 `python3 hint.py 4.2`
>
> `car.py`, `steer(near, point, ...)`: return the whole arc, not only its end. The angles are `np.linspace(-steer_max, steer_max, ANGLES)`, and `a[-1]` is the last pose of the arc `a`.
>
> <details><summary>Placeholder 4.2 in <code>student/car.py</code></summary>
>
> ```python
> # TODO STUDENT 4.2
> raise NotImplementedError("STUDENT 4.2")
> ```
>
> </details>

**Planning.** Start the node with `task:=1 -p path:=car -p seed:=1`. RViz draws the edges of the tree as arcs. Measure the seeds 1, 2 and 3, then set the heading weight to 0 and measure them again:

```bash
ros2 param set /nav heading_weight 0.0
```

**Table 8:** Car RRT in task 1. Iterations / path in m; a dash if no path was found.

|  | `seed` 1 | `seed` 2 | `seed` 3 |
|---|---|---|---|
| `heading_weight` 0.5 |   |   |   |
| `heading_weight` 0.0 |   |   |   |

- Compare with [table 2](3-Task-1-the-RRT). Why does the car RRT need more iterations than the RRT of task 1?
- With `heading_weight` 0.0 the nearest node is the nearest in $`x`$ and $`y`$, as in task 1. Why does the car RRT then often fail? Look at the headings of the nodes in RViz.

> **👁 What you should see**
>
> <img src="images/run_cartree.png" alt="run_cartree">
>
> `path:=car`, `-p seed:=1`. Edges from blue (first) to red (last); amber: path. Terminal output (numbers vary between runs, times depend on the computer):
>
> ```text
> [nav]: map 220 x 160 cells of 0.1 m, inflated by 0.4 m
> [nav]: plan: car RRT 4410 iterations, 709 nodes, path 24.50 m (491 points), 826 ms
> ```

**Driving.** Restart terminal 1 before each run, so that the car starts at its spawn point. Run the node with `task:=2` and `seed:=1`, first with `path:=rrt`, the path of task 2.3, then with `path:=car`, and for the last two rows of table 9 with a different `steer_max`:

```bash
ros2 run ohm_navigation nav_node.py --ros-args -p task:=2 -p seed:=1 -p path:=car -p steer_max:=20.0
```

Terminal 2 prints the maximum distance to the path at the end of the path.

**Table 9:** The car in task 2 with `seed:=1`. Values from terminals 1 and 2; *max* is the largest distance of the car to the path.

| `path` | `steer_max` | time in s | path in m | max in m | contacts |
|---|---|---|---|---|---|
| `rrt` | – |   |   |   |   |
| `car` | 30.0 |   |   |   |   |
| `car` | 20.0 |   |   |   |   |
| `car` | 45.0 |   |   |   |   |

- Where does the car touch a wall on the RRT path? Compare the corners of the path with $`R_\text{min}`$. The mecanum robot drove the same path in task 2.3 without contacts. Why?
- With `steer_max` 20 the planner assumes a larger radius than the car needs, with 45 a smaller one than the car can drive. What does each cost?
- Why does the car path get no shortcut?

> **👁 What you should see**
>
> <img src="images/run_car.png" alt="run_car">
>
> `car:=true`, `-p seed:=1`. Green: path, red: driven, black $`\times`$: wall contact. Terminal output (numbers vary between runs, times depend on the computer):
>
> ```text
> terminal 2, path:=rrt:
> [nav]: plan: RRT 2093 iterations, 775 nodes, path 31.22 m (65 points), shortcut 25.04 m (7 points), 82 ms
> [nav]: t 63.6 s: end of the path after 63.6 s, distance to the path mean 0.06 m, max 0.42 m
> terminal 1:
> [monitor]: GOAL after 63.6 s: driven 25.27 m, path 25.04 m, nearest echo 0.26 m, contacts 3
> terminal 2, path:=car:
> [nav]: plan: car RRT 4410 iterations, 709 nodes, path 24.50 m (491 points), 636 ms
> [nav]: t 60.1 s: end of the path after 60.1 s, distance to the path mean 0.03 m, max 0.08 m
> terminal 1:
> [monitor]: GOAL after 60.1 s: driven 24.04 m, path 24.50 m, nearest echo 0.35 m, contacts 0
> ```

> **✅ Checkpoint**
>
> `python3 check.py 4` passes and tables 8 and 9 are filled in. With `seed:=1` the reference solution needs 4410 iterations and 709 nodes for a path of 24.5 m.
