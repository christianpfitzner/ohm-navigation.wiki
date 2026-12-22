⏱ 55 min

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

**Configuration space.** The robot is a disc of radius 0.21 m. The node inflates every wall by 0.4 m (radius plus margin; script, obstacle inflation, figure 5.3), so the planner can treat the robot as a point. The result is the boolean array `free`. This part is given; RViz shows the inflated walls in cyan.

**Algorithm.** The tree starts at the robot. In each iteration the RRT draws a random point $`{q_\text{rand}}`$ and finds the tree node nearest to it. From that node it moves at most $`\varepsilon`$ towards $`{q_\text{rand}}`$. If this segment is collision-free, its end point $`{q_\text{new}}`$ becomes a new node, and the node it started from becomes its parent (fig. 3). When a new node is within $`\varepsilon`$ of the goal and the segment to the goal is free, the goal is added and the search stops. The path is found by following the parents from the goal back to the start.

Random samples fall mostly into large empty regions, and the node nearest to such a sample lies at the boundary of the tree. The tree therefore grows into unexplored space first (Voronoi bias). Reference: S. M. LaValle, *Rapidly-exploring random trees: a new tool for path planning*, Iowa State University, 1998.

<img src="images/inline1.png" alt="figure">

*Figure 3: One iteration of the RRT. Node 3 is nearest to $`{q_\text{rand}}`$. A step of length $`\varepsilon`$ towards $`{q_\text{rand}}`$ gives $`{q_\text{new}}`$, which becomes node 5 with parent 3. Right: the array `parent`.*

**Data structure.** `nodes` is an $`N \times 2`$ numpy array of points in the order they were added; `nodes[0]` is the start. `parent[i]` is the index of the parent of node $`i`$, and `parent[0] = -1`. The first `n` rows hold the current tree; the next node goes into row `n`.

> **Pseudo code: rrt**
>
> <img src="images/inline2.png" alt="pseudo code">

> **Pseudo code: sample**
>
> <img src="images/inline3.png" alt="pseudo code">

> ✏️ **STUDENT 1.1** &nbsp; 📄 [`student/rrt.py`, lines 37–38](https://github.com/christianpfitzner/ohm-navigation/blob/master/student/rrt.py#L37-L38) &nbsp; 💡 `python3 hint.py 1.1`
>
> `rrt.py`, `sample(rng, bounds, goal, goal_bias)`: `rng.random()` returns a number in $`[0, 1)`$, `rng.uniform(a, b)` a number in $`[a, b)`$.
>
> <details><summary>Placeholder 1.1 in <code>student/rrt.py</code></summary>
>
> ```python
> # TODO STUDENT 1.1
> raise NotImplementedError("STUDENT 1.1")
> ```
>
> </details>

> **Pseudo code: nearest and steer**
>
> <img src="images/inline4.png" alt="pseudo code">

> ✏️ **STUDENT 1.2** &nbsp; 📄 [`student/rrt.py`, lines 43–44](https://github.com/christianpfitzner/ohm-navigation/blob/master/student/rrt.py#L43-L44) &nbsp; 💡 `python3 hint.py 1.2`
>
> `rrt.py`, `nearest(nodes, point)`: compute all distances at once with `np.hypot`, then use `np.argmin`. This runs in every iteration on up to several thousand nodes, so do not use a Python loop.
>
> <details><summary>Placeholder 1.2 in <code>student/rrt.py</code></summary>
>
> ```python
> # TODO STUDENT 1.2
> raise NotImplementedError("STUDENT 1.2")
> ```
>
> </details>

> ✏️ **STUDENT 1.3** &nbsp; 📄 [`student/rrt.py`, lines 51–52](https://github.com/christianpfitzner/ohm-navigation/blob/master/student/rrt.py#L51-L52) &nbsp; 💡 `python3 hint.py 1.3`
>
> `rrt.py`, `steer(near, point, step)`: `dx`, `dy` and `d` are given.
>
> <details><summary>Placeholder 1.3 in <code>student/rrt.py</code></summary>
>
> ```python
> # TODO STUDENT 1.3
> raise NotImplementedError("STUDENT 1.3")
> ```
>
> </details>

> **Pseudo code: collision_free**
>
> <img src="images/inline5.png" alt="pseudo code">

> ✏️ **STUDENT 1.4** &nbsp; 📄 [`student/rrt.py`, lines 61–62](https://github.com/christianpfitzner/ohm-navigation/blob/master/student/rrt.py#L61-L62) &nbsp; 💡 `python3 hint.py 1.4`
>
> `rrt.py`, `collision_free(a, b, free, grid)`: `np.linspace(0.0, 1.0, n)` gives the values of $`t`$, `grid.cell(x, y)` the cell of a point, `grid.inside(*cell)` whether the cell is on the map.
>
> <details><summary>Placeholder 1.4 in <code>student/rrt.py</code></summary>
>
> ```python
> # TODO STUDENT 1.4
> raise NotImplementedError("STUDENT 1.4")
> ```
>
> </details>

> ✏️ **STUDENT 1.5** &nbsp; 📄 [`student/rrt.py`, lines 81–83](https://github.com/christianpfitzner/ohm-navigation/blob/master/student/rrt.py#L81-L83) &nbsp; 💡 `python3 hint.py 1.5`
>
> `rrt.py`, `rrt(...)`: the lines marked 1.5 in the pseudo code. `math.dist(a, b)` is $`{\lVert a - b \rVert}`$.
>
> <details><summary>Placeholder 1.5 in <code>student/rrt.py</code></summary>
>
> ```python
> # add q_new to the tree; stop when the goal can be added as well
> # TODO STUDENT 1.5
> raise NotImplementedError("STUDENT 1.5")
> ```
>
> </details>

> **Pseudo code: backtrack**
>
> <img src="images/inline6.png" alt="pseudo code">

> ✏️ **STUDENT 1.6** &nbsp; 📄 [`student/rrt.py`, lines 91–93](https://github.com/christianpfitzner/ohm-navigation/blob/master/student/rrt.py#L91-L93) &nbsp; 💡 `python3 hint.py 1.6`
>
> `rrt.py`, `backtrack(nodes, parent, goal)`: append each point as a tuple of two floats. If the goal was not reached, `goal` is $`-1`$ and the path stays empty.
>
> <details><summary>Placeholder 1.6 in <code>student/rrt.py</code></summary>
>
> ```python
> # TODO STUDENT 1.6
> raise NotImplementedError("STUDENT 1.6")
> return path
> ```
>
> </details>

Start the node with `task:=1`. It plans once; the robot does not move. RViz animates the tree in the order the nodes were added over 4 s and then shows the path. Terminal 2 prints the number of iterations, the number of nodes, the path length and the planning time. Without a seed every run gives a different tree; `-p seed:=3` makes it repeatable. Fill in table 2. Under *route* write **O** if the path passes through the opening between the two upper left rooms, **D** if it goes through the doors and the corridor.

**Table 2:** RRT with the default parameters. Values from terminal 2.

|  | iterations | nodes | path in m | ms | route |
|---|---|---|---|---|---|
| `seed:=1` |   |   |   |   |   |
| `seed:=2` |   |   |   |   |   |
| `seed:=3` |   |   |   |   |   |
| `seed:=4` |   |   |   |   |   |
| `seed:=5` |   |   |   |   |   |

- Watch the tree grow. Why does it reach the far rooms before it has filled the start room?
- The paths are about 26 m to 38 m long; the shortest path is about 22 m. Why does the RRT not find the shortest path, and why is the path different for every seed?
- Why does `collision_free` check a point every half cell and not only the two end points?

> **👁 What you should see**
>
> <img src="images/run_tree.png" alt="run_tree">
>
> `-p seed:=1`. Tree edges from blue (first) to red (last); amber: path. Terminal output (numbers vary between runs, times depend on the computer):
>
> ```text
> [nav]: map 220 x 160 cells of 0.1 m, inflated by 0.4 m
> [nav]: plan: RRT 2093 iterations, 775 nodes, path 31.22 m (65 points), 114 ms
> ```

> **✅ Checkpoint**
>
> `python3 check.py 1` passes and table 2 is filled in. With `seed:=1` the reference solution needs 2093 iterations and 775 nodes. Your numbers differ if your code draws the random numbers in a different order.
