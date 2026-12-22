**Repository.** Fork `ohm-navigation` on GitHub and clone your fork into the `src/` folder of your workspace. Update the simulator:

```bash
git clone git@github.com:<your-name>/ohm-navigation.git
```

```bash
git -C ir-mecanum-lab pull
```

Commit and push after every task.

**Build.** Build once and source the workspace in every new terminal:

```bash
colcon build --symlink-install --packages-select mecanum_lab_interfaces mecanum_lab ohm_navigation
```

```bash
source install/setup.bash
```

With `--symlink-install` a change to your code needs no new build, only a restart of the node.

**Simulator.** This starts the simulator, the map server, the monitor and RViz:

```bash
ros2 launch ohm_navigation navigation.launch.py
```

**Your files.** You write code in `student/rrt.py` (task 1), `student/follow.py` (task 2) and `student/car.py` (task 4). Each gap looks like this:

```python
def nearest(nodes, point):
    """Index of the row of nodes (N x 2) closest to point. numpy on the whole array, no Python loop."""
    # TODO STUDENT 1.2
    raise NotImplementedError("STUDENT 1.2")
```

Replace the `raise` line with your code. The docstring says what the function returns; the pseudo code and the box *STUDENT* of the block in this handout say how.

> **numpy** operates on whole arrays: `np.hypot(dx, dy)` computes the length of every vector, `a * b` multiplies element-wise, `np.argmin(a)` returns the index of the smallest entry, and `a[mask]` keeps the entries where the boolean array `mask` is `True`. For a 2D array, `nodes[i]` is row `i` and `nodes[:, 0]` the first column; `free[row, col]` and `free[cell]` with `cell = (row, col)` read a single cell.

**The node.** `student/nav_node.py` is given. It subscribes to the map, the pose and the scan, calls your functions, publishes the velocity command and draws the tree in RViz. Start it in a second terminal:

```bash
ros2 run ohm_navigation nav_node.py --ros-args -p task:=1
```

If a function is still missing, the node stops with `NotImplementedError: STUDENT 1.1`.

**Tests.** The tests call your functions on small examples. In the folder `ohm-navigation`:

```bash
python3 check.py 1.4
```

or from any folder:

```bash
ros2 run ohm_navigation check.py 1.4
```

`check.py 1.4` runs the tests of block 1.4 and shows what failed. `check.py 1` lists the blocks of task 1 as *empty*, *fails* or *passes*; `check.py` without an argument lists all blocks.

**Terminals.** Use three terminals, all in the workspace and sourced:

|  |  |  |
|---|---|---|
| terminal 1 | simulator, map, monitor, RViz | the monitor prints here |
| terminal 2 | your node | restart it after every code change |
| terminal 3 | tests, hints, `ros2 param set` |   |

Each task starts with a box *Running* that lists the commands for terminals 1 and 2, and ends with a box *What you should see*.

**Monitor.** A run starts with every start of your node and, in task 2, with every new goal, point or parameter value. Every 5 s the monitor prints the distance driven, the smallest range of any scan (the robot radius is 0.21 m), the number of wall contacts and the distance to the goal. At the end of the path it prints the time.

**RViz.** Grey: map. Red dots: scan. White arrow: robot. Green cylinder: goal. In task 1 RViz also shows the inflated walls in cyan, the tree from blue (first edges) to red (last edges) and the RRT path in amber. (In December RViz shows the tree in other colours. `-p xmas:=false` gives the colours of this handout.) Task 2 adds the path the robot follows in green and the carrot as an orange ball. *2D Goal Pose* in the toolbar sets a new goal (tasks 1, 2.3 and 4) or point (task 2.1): click and drag in the map.

**Hints.** Each block has three hints: the idea, the Python functions to use, and the code. Each call shows the next hint:

```bash
python3 hint.py 1.4
```

`python3 hint.py` without an argument lists the hints you have opened. The first hint of a block is available at once. The next one requires an attempt of your own (the `raise` line removed) and opens five minutes after the previous one.

<img src="images/nodegraph.png" alt="nodegraph">

*Figure 2: Nodes and topics. Red: your node. Grey: given. The monitor also reads `/muster/truth`, `/muster/scan` and `/sim/robots`.*
