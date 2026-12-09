# Frontier Exploration ROS2 Package

> **Origin:**
> - The explorer was developed by James Phelan ([JHPHELAN](https://github.com/JHPHELAN)) with GitHub Copilot on his
>   robot *Stormy the Stingray*, in the Articubot One `exploration` branch
>   ([original explorer](https://github.com/JHPHELAN/articubot_one/blob/954796f/scripts/frontier_explorer.py)).
> - Sergei Grichine ([slgrobotics](https://github.com/slgrobotics)) separated it into this robot-agnostic package with
>   Codex/ChatGPT and handed it back. Thanks, Sergei.

**Contents:**

- [What is this package for?](#what-is-this-package-for)
- [Build and run](#build-and-run)
- [Configuration](#configuration)
- [How it selects a goal](#how-it-selects-a-goal)
- [Tuning history](#tuning-history)
- [Attribution](#attribution)

-------------

## What is this package for?

When a robot maps a room, the edge between the space it has seen and the space it has yet to see is called a frontier. This package helps a robot choose an open spot along that edge and asks Nav2 to guide it there. As the robot moves, its lidar can see more of the room and SLAM can extend the map.

## Build and run

> Tested under Ubuntu 26.04.1 ROS2 Lyrical Luth (Seggy, Gazebo) and Ubuntu 24.04 ROS2 Jazzy (Stingray, Raspberry Pi 5).

Start the robot’s SLAM and Nav2 stack separately. Build from your workspace (use `/opt/ros/jazzy` on Jazzy):

```bash
cd ~/robot_ws
source /opt/ros/lyrical/setup.bash
colcon build --packages-select frontier_exploration_jp
source install/local_setup.bash
```

The default profile starts evaluating frontiers as soon as a map and TF are available. It logs candidates in dry-run mode. For Seggy in Gazebo, use the packaged live profile:

```bash
ros2 launch frontier_exploration_jp frontier_explorer.launch.py \
  use_sim_time:=true \
  "params_file:=$HOME/robot_ws/src/frontier_exploration_jp/config/seggy_sim.yaml"
```

The node logs the full YAML path and effective parameters. In live mode, a successful path check is followed by a Nav2 goal. Press Ctrl+C to stop the explorer and cancel its active goal.

For manual control, launch with `autostart:=false` and call the node’s standard ROS service. Set `data: false` to pause and cancel the current goal.

```bash
ros2 service call /frontier_explorer/set_exploration_enabled std_srvs/srv/SetBool '{data: true}'
```

Jazzy and Lyrical differ in the Nav2 Simple Commander API (Lyrical returns a `RunningTask` handle from
`goToPose()`; Jazzy returns a bool). The node detects which one is installed, so the same code runs on both.

## Configuration

Set `dry_run: false` to send goals. The launch arguments `autostart` and `dry_run` can override YAML values. Set `map_topic`, `costmap_topic`, `global_frame`, and `robot_base_frame` to match the robot. Relative topic names follow the launch namespace, and Simple Commander uses the same namespace and clock. Use the `/**/frontier_explorer` YAML selector for a profile shared across namespaces.

The defaults preserve the original Python explorer’s tuning. Goal-cell and path-cost limits use the Nav2 occupancy-grid scale from 0 to 100. Set `no_path_recovery_cycles: 0` to disable automatic costmap clearing after repeated no-path cycles. This package uses its own parameter names for exploration thresholds.

## How it selects a goal

The explorer groups known-free cells that touch unknown space. It scores the groups using size, distance, and clearance. It filters small unknown pockets, recent destinations, failed goal regions, and high-cost destinations. The representative goal is a free cell in the cluster close to its centroid.

In live mode, Nav2 Simple Commander computes a path to each candidate in score order. The explorer rejects excessive detours and paths that cross inflated obstacle costs above its threshold. It dispatches one goal at a time and monitors the result or timeout. SLAM supplies the map, and Nav2 plans and drives the robot. [Simple Commander API](https://docs.nav2.org/rolling/configuration_and_development/simple_commander_api/simple_commander_api/)

## Tuning history

The defaults were tuned on Stormy, a small differential-drive robot (about 0.28 m wide) exploring a real
house with RTAB-Map and Nav2. Why they are what they are:

| Parameter | Default | Why |
| --- | --- | --- |
| `min_cluster_size` | 6 | 15 was tried to suppress phantom gaps, but on a fresh map 174 of 177 clusters were rejected (average ~1.9 cells per cluster early on), which starved the explorer. Phantom gaps are handled by the clearance check instead. |
| `min_clearance_m` | 0.40 | Reject goals closer than this to an occupied cell. With a ~0.14 m half-width this leaves ~26 cm per side. 0.45 starved startup; 0.30 was too permissive. |
| `cluster_score_cap`, `distance_score_weight` | 30, 2.5 | Nearer-first preference ("nearest open nook before farthest field"): cap the size bonus so a giant remote frontier can't outweigh a modest nearby one. Score = min(size, cap) - weight x distance + `clearance_score_weight` x clearance. |
| `max_path_detour_ratio` | 3.0 | Reject goals whose planned path is much longer than the straight line (routing around the whole house through chair-leg gauntlets). 2.5 missed back-door routes; 2.0 rejected normal cross-room hallway goals (paths through doorways are naturally 2-3x); 3.0 still rejects the 4-7x nonsense seen in logs. |
| `blacklist_radius_m` | 0.8 | After `failures_before_blacklist` failures, blacklist a radius (about one robot length), not just the exact spot, so nearby variants of the same impossible passage are skipped. |
| `min_unknown_pocket_cells` | 25 | "Get your nose out of there": once the lidar has outlined a small pocket (under a step stool, between chair legs), slivers of unknown still look like frontiers. 25 cells is about 25 x 25 cm at 0.05 m/cell. |
| `path_clearance_max_cost` | 90 | Sample the planned path against the inflated global costmap and reject squeezes (e.g. a 30 cm gap between chair legs). 90 sits just below inscribed (99), so normal doorways pass. |
| `goal_cost_check`, `goal_max_cost` | true, 90 | Reject goals that sit in an obstacle's inflation halo, or are still unknown in the global costmap (which lags the map), before asking the planner. This removed a flood of planner aborts (status 6). |

## Attribution

The frontier algorithm comes from the Articubot One `exploration` branch, where James Phelan developed it with GitHub Copilot on Stormy the Stingray. Sergei Grichine packaged it as this standalone ROS 2 package and shared the accompanying explanation with the HomeBrew Robotics Club. [Original explorer](https://github.com/JHPHELAN/articubot_one/blob/954796f/scripts/frontier_explorer.py) · [Original explanation](https://github.com/JHPHELAN/articubot_one/blob/954796f/README.md)
