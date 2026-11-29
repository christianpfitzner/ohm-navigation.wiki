⏱ 60 min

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
> ros2 run ohm_navigation nav_node.py --ros-args -p task:=2
> ```

The map is an occupancy grid. Every free cell is a node of a graph, connected to its 8 neighbours: an edge of 0.1 m straight, $`0.1\sqrt2`$ m diagonal (script, figure 5.13).

**Inflation.** The robot is no point: it is a circle of radius 0.21 m. Grow every wall by the radius (and a margin, together 0.4 m), then the centre of the robot may go wherever the grown map is free (script, obstacle inflation, figure 5.3). On a grid this is a dilation: shift the map by every offset inside a disc of the radius and combine all shifted copies with *or*.

> ✏️ **STUDENT 2.1** &nbsp; 📄 [`student/planner.py`, lines 42–45](https://github.com/christianpfitzner/ohm-navigation/blob/master/student/planner.py#L42-L45) &nbsp; 💡 `python3 hint.py 2.1`
>
> `planner.py`, `inflate(occupied, radius, resolution)`: for every offset with $`\Delta_\text{row}^2 + \Delta_\text{col}^2 \le`$ `r2`, or the shifted map onto `inflated`. `shift(occupied, d_row, d_col)` is given.
>
> <details><summary>Placeholder 2.1 in <code>student/planner.py</code></summary>
>
> ```python
> # only the offsets inside the disc, d_row^2 + d_col^2 <= r2; for those, or the grid shifted by
> # (d_row, d_col) onto `inflated`: shift(occupied, d_row, d_col)
> # TODO STUDENT 2.1
> raise NotImplementedError("STUDENT 2.1")
> ```
>
> </details>

> **📖 Lecture script, section 5.1.3, Dijkstra's algorithm**
>
> 1. All nodes get the cost $`\infty`$, the start 0. No node has a predecessor.
> 2. While unvisited nodes remain, take the node with the smallest cost, and
>
>    1. record it as visited;
>    2. for all unvisited neighbours compute $`c = c_v + c_i`$: its cost plus the edge;
>    3. if that is smaller than the neighbour's cost, it is the new cost and the node its predecessor.
>
> Stop when the goal is taken. The path is read backwards from the goal along the predecessors.

“The node with the smallest cost” is a priority queue. Python's `heapq` is one: a list of entries `(cost, cell)`, and `heappop` returns the smallest. A cell can be in the queue more than once (each time its cost went down). The first time it comes out it is finished: `closed`. Later entries of a closed cell are old ones; skip them.

> ✏️ **STUDENT 2.2** &nbsp; 📄 [`student/planner.py`, lines 66–69](https://github.com/christianpfitzner/ohm-navigation/blob/master/student/planner.py#L66-L69) &nbsp; 💡 `python3 hint.py 2.2`
>
> `planner.py`, `dijkstra(...)`: pop the smallest entry; skip it if its cell is closed; close the cell; stop at the goal. (Steps 2 and 2a.)
>
> <details><summary>Placeholder 2.2 in <code>student/planner.py</code></summary>
>
> ```python
> # take the entry with the smallest cost out of the queue; an entry of a closed cell is an old one:
> # skip it (continue). Otherwise close the cell, and stop the loop (break) when it is the goal
> # TODO STUDENT 2.2
> raise NotImplementedError("STUDENT 2.2")
> ```
>
> </details>

> ✏️ **STUDENT 2.3** &nbsp; 📄 [`student/planner.py`, lines 77–81](https://github.com/christianpfitzner/ohm-navigation/blob/master/student/planner.py#L77-L81) &nbsp; 💡 `python3 hint.py 2.3`
>
> `planner.py`, `dijkstra(...)`: relax the neighbour `nb`: the new cost, and if it is smaller, the cost, the parent and a new entry in the queue with the priority `new + h(nb)`. `h` is 0 for now. (Steps 2b and 2c.)
>
> <details><summary>Placeholder 2.3 in <code>student/planner.py</code></summary>
>
> ```python
> # the cost of the way to nb through cell: cost of cell plus the length of the edge in m.
> # Cheaper than what nb has? Then that is nb's new cost, cell its parent, and nb goes into the
> # queue with the priority new cost + h(nb)
> # TODO STUDENT 2.3
> raise NotImplementedError("STUDENT 2.3")
> ```
>
> </details>

> ✏️ **STUDENT 2.4** &nbsp; 📄 [`student/planner.py`, lines 90–93](https://github.com/christianpfitzner/ohm-navigation/blob/master/student/planner.py#L90-L93) &nbsp; 💡 `python3 hint.py 2.4`
>
> `planner.py`, `backtrack(parent, start, goal)`: from the goal along `parent` to the start, then turn the list round.
>
> <details><summary>Placeholder 2.4 in <code>student/planner.py</code></summary>
>
> ```python
> # follow parent[...] from the goal until the start is in the list, then turn the list round
> # TODO STUDENT 2.4
> raise NotImplementedError("STUDENT 2.4")
> return path
> ```
>
> </details>

Start the node with `task:=2`. It plans once and the robot stands. RViz shows the closed cells in the order Dijkstra closed them, for 4 s, then the path. Terminal 2 prints the numbers. Set other goals with *2D Goal Pose*. Then plan with other radii (`-p radius:=0.21`, and so on). Fill in table 3.

**Table 3:** Dijkstra from the start to the goal. Fill in from terminal 2.

| `radius` in m | path in m | cells closed | ms | which way |
|---|---|---|---|---|
| 0.21 |   |   |   |   |
| 0.4 |   |   |   |   |
| 0.5 |   |   |   |   |
| 0.8 |   |   |   |   |

- How do the closed cells grow in RViz? Why in this shape?
- The path runs along the cyan border, close to the walls. Why is that the shortest path? Would you drive it with a real robot?
- From which radius on does the 1 m opening close? Compute it, then check it.
- Why does the loop stop when the goal comes out of the queue, and not when it first goes in?

> **👁 What you should see**
>
> <img src="images/run_dijkstra.png" alt="run_dijkstra">
>
> Blue to red: the cells Dijkstra closed, by their cost (in blocks of 0.5 m); green: the path. Terminals 2 and 1 (the numbers change from run to run, the ms with the computer):
>
> ```text
> [nav]: map 220 x 160 cells of 0.1 m, inflated by 0.4 m
> [nav]: plan: Dijkstra 195 cells, 22.09 m, 15790 cells closed, 65 ms
> ```

> **✅ Checkpoint**
>
> `python3 check.py 2` passes. Dijkstra closes about 16 000 of the 35 000 cells and finds 22 m through the opening and the door of the upper middle room.
