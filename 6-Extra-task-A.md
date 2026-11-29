*if time is left*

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
> ros2 run ohm_navigation nav_node.py --ros-args -p task:=2 -p astar:=true
> ```

Dijkstra closes cells in every direction, also away from the goal. A\* takes out of the queue the cell with the smallest $`f = c + h`$: the cost so far plus an estimate $`h`$ of the cost to the goal (script, A\*). The Euclidean distance (5.6) is never longer than the real way, so the path stays the shortest. In your code $`h`$ is the function `h` of 2.3: with `astar:=true` the node passes your estimate.

> ✏️ **STUDENT Z.1** &nbsp; 📄 [`student/planner.py`, lines 98–99](https://github.com/christianpfitzner/ohm-navigation/blob/master/student/planner.py#L98-L99) &nbsp; 💡 `python3 hint.py Z.1`
>
> `planner.py`, `distance(cell, goal, resolution)`: the Euclidean distance between the two cells, in m.
>
> <details><summary>Placeholder Z.1 in <code>student/planner.py</code></summary>
>
> ```python
> # TODO STUDENT Z.1
> raise NotImplementedError("STUDENT Z.1")
> ```
>
> </details>

- Compare the cells closed and the ms with [table 3](4-Task-2-Dijkstra-on-the-grid) (radius 0.4). Is the path the same?
- Set a goal in the lower left room with *2D Goal Pose*. Where does A\* save the least? Why?
- What happens with $`h`$ ten times too large (forget the resolution)? Try it.

> **👁 What you should see**
>
> <img src="images/run_astar.png" alt="run_astar">
>
> `astar:=true`. Terminals 2 and 1 (the numbers change from run to run, the ms with the computer):
>
> ```text
> [nav]: map 220 x 160 cells of 0.1 m, inflated by 0.4 m
> [nav]: plan: A* 195 cells, 22.09 m, 7377 cells closed, 35 ms
> ```
