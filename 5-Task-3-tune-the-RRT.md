⏱ 25 min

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
> ros2 run ohm_navigation nav_node.py --ros-args -p task:=1 -p seed:=1
> ```

The node accepts new parameter values while it runs and plans again after each change. Set them from terminal 3, for example:

```bash
ros2 param set /nav step 0.2
```

```bash
ros2 param set /nav seed 2
```

Terminal 2 prints the new value and the result of the new plan. The parameters of the RRT:

| parameter | default | meaning |
|---|---|---|
| `step` | 0.5 | maximum edge length $`\varepsilon`$ in m |
| `goal_bias` | 0.05 | probability $`p_\text{goal}`$ that a sample is the goal |
| `iterations` | 10000 | maximum number of iterations |
| `radius` | 0.4 | inflation of the walls in m |
| `seed` | $`-1`$ | seed of the random numbers, $`-1`$ = a new one for every plan |

**Edge length.** Measure each value of `step` with the seeds 1, 2 and 3; all other parameters keep their defaults. In each cell of table 6 write the number of iterations, the path length after the shortcut and the route (**O** or **D** as in task 1), for example `2093 / 25.0 / O`. Write a dash if no path was found.

**Table 6:** Edge length `step`. Iterations / path after the shortcut in m / route.

| `step` | `seed` 1 | `seed` 2 | `seed` 3 |
|---|---|---|---|
| 0.1 |   |   |   |
| 0.2 |   |   |   |
| 0.5 |   |   |   |
| 1.0 |   |   |   |
| 2.0 |   |   |   |
| 5.0 |   |   |   |

- Small `step`: why does the RRT need more iterations, and why does it fail with 0.1 m? Look at the planning time as well.
- Large `step`: which route do the paths take? Why does a long edge rarely pass the opening, which leaves only 0.2 m between the inflated walls?

**Other parameters.** Set `step` back to 0.5. Change one parameter at a time, measure it with the seeds 1, 2 and 3, and set it back to its default before the next row of table 7.

**Table 7:** Other parameters with `step` 0.5. Iterations / path after the shortcut in m / route.

|  | `seed` 1 | `seed` 2 | `seed` 3 |
|---|---|---|---|
| `goal_bias` 0.0 |   |   |   |
| `goal_bias` 1.0 |   |   |   |
| `iterations` 2000 |   |   |   |
| `radius` 0.3 |   |   |   |
| `radius` 0.5 |   |   |   |

- How many nodes does the tree have with `goal_bias` 1.0, and why? The RRT also works with `goal_bias` 0.0. Why is a small goal bias still useful?
- Which seeds fail with `iterations` 2000? From the iterations in [tables 2](3-Task-1-the-RRT) and 6: how large would you set `iterations` so that hardly a plan fails? Is there a value that guarantees a path?
- What does `radius` 0.5 change at the opening? A real robot does not know its pose exactly. What can happen with `radius` 0.3?

**Your choice.** Which parameters would you choose for this hall, and why? Which `step` would you choose for a hall without the narrow opening?

> **✅ Checkpoint**
>
> tables 6 and 7 are filled in. For comparison, the reference solution with `seed` 1 and `step` 0.2 needs 5007 iterations and finds a path of 23.1 m through the opening.
