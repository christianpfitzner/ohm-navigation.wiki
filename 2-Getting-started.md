**Your own copy.** Fork `ohm-navigation` on GitHub (button *Fork* at the top right), then clone your fork into the `src/` folder of your workspace. Update the simulator:

```bash
git clone git@github.com:<your-name>/ohm-navigation.git
```

```bash
git -C ir-mecanum-lab pull
```

Commit after every task and push, so nothing is lost at the end of the session.

**Build.** Build once, then source the workspace in every new terminal:

```bash
colcon build --symlink-install --packages-select mecanum_lab_interfaces mecanum_lab ohm_navigation
```

```bash
source install/setup.bash
```

You do not need to build again after a change to your code. Start the node again.

**Simulator.** One launch file starts the simulator in the hall `rooms`, the map, the monitor and RViz:

```bash
ros2 launch ohm_navigation navigation.launch.py
```

The robot stands still until your node sends commands.

**Your files.** `student/reactive.py` (task 1), `student/planner.py` (task 2) and `student/follow.py` (task 3). You write only the few lines in the middle, marked

```python
# take the entry with the smallest cost out of the queue; ...
# TODO STUDENT 2.2
raise NotImplementedError("STUDENT 2.2")
```

The comment above it says in words what goes there; the equation is in the task of this handout. Replace the `raise` line by your code.

> **numpy** works on whole arrays: `np.cos(angles)` is the cosine of every angle, `a * b` multiplies element by element, `np.sum(a)` adds up, `a[mask]` keeps the entries where the bool array `mask` is `True`. A grid is a 2D array: `grid[row, col]` or `grid[cell]` with `cell = (row, col)`.

**The node.** `student/nav_node.py` is given. It subscribes to the scan, the pose and the map, calls your functions and publishes the command. It runs in a second terminal:

```bash
ros2 run ohm_navigation nav_node.py --ros-args -p task:=1
```

If a function is not written yet, the node stops with `NotImplementedError: STUDENT 1.1`: that is the next one to write.

**Self check.** The tests try your functions on small made-up cases. In the folder `ohm_navigation`:

```bash
python3 check.py 2.3
```

The same from any folder:

```bash
ros2 run ohm_navigation check.py 2.3
```

`check.py 2.3` runs the tests of block 2.3 and shows what went wrong, `check.py 2` lists every block of task 2 as *empty*, *fails* or *passes*, `check.py` alone every block of the lab.

**Three terminals.** All of them in the workspace, sourced.

|  |  |  |
|---|---|---|
| terminal 1 | simulator, map, monitor, RViz | the monitor prints here |
| terminal 2 | your node | Ctrl-C and start again after every change |
| terminal 3 | tests, hints, `ros2 topic` |   |

Every task starts with a box *Running*: what terminals 1 and 2 run. It ends with *What you should see*: the run and the terminals when the task is done.

**The monitor.** Each start of your node is a new run. Every 5 s the monitor prints, from the start of the run: how far the robot drove, the shortest range any scan saw (the robot's radius is 0.21 m), the number of wall contacts and the distance to the goal. When the goal is reached it prints the time.

**RViz.** Grey: the map. Red dots: the scan. White arrow: the robot. Green cylinder: the goal. Task 1 adds an orange arrow ($`\alpha`$); task 2 the cells Dijkstra closed (blue cheap, red expensive), cyan where the robot may not go, and the path in green; task 3 the carrot (orange ball). The button *2D Goal Pose* in the tool bar sets a new goal: click and drag in the map.

**Hints.** Stuck? Every block has three hints: the idea, how to write it in Python, and at last the code. Each call opens the next one, in the folder `ohm-navigation`:

```bash
python3 hint.py 2.2
```

`python3 hint.py` alone shows the hints you have opened. The first hint of a block opens at once, the next one only after a try of your own (the `raise` line is gone) and five minutes after the previous one.

<img src="images/nodegraph.png" alt="nodegraph">

*Figure 2: The nodes and topics of the lab. Red: your node. Grey: given. The monitor also reads `/muster/truth`, `/muster/scan` and `/sim/robots`.*
