# Hospital UV-C Vacuum Robot
 
A simulated autonomous disinfection robot for a hospital room, built on **ROS 2 Jazzy** and **Gazebo Harmonic (Gz Sim)**. A differential-drive robot with a 360° lidar moves around a room, either by reactive obstacle avoidance or by Nav2 navigation. A safety node only allows the UV-C emitter to switch on while the robot is stationary.
 
> **Status:** simulation / learning project. It demonstrates ROS 2 packaging, differential-drive kinematics, TF, reactive control, and Nav2/SLAM configuration. It is not a finished system.
 
---
 
## Features
 
- Differential-drive dead-reckoning odometry (`odom → base_link` TF and `/odom`)
- Two reactive lidar-based behaviors: a simple explorer and a multi-sector obstacle avoider
- UV-C safety interlock: UV can only turn on when the robot is stopped, and is forced off when motion starts
- URDF/xacro robot model with wheels, caster, lidar and UV-C emitter
- Gazebo hospital-room world and a pre-made occupancy map
- Nav2 launch and parameter set (MPPI controller, NavFn planner, collision monitor)
- slam_toolbox mapping configuration
## Requirements
 
- Ubuntu 24.04 (native or WSL2)
- ROS 2 Jazzy
- Gazebo Harmonic via `ros-jazzy-ros-gz`
- `xacro`, `robot_state_publisher`, `joint_state_publisher`, `teleop_twist_keyboard`
- For navigation: `nav2_bringup` packages; for mapping: `slam_toolbox`
`setup.sh` installs the dependencies on a fresh WSL2 machine. `SETUP_GUIDE_JAZZY.md` has the step-by-step version.
 
## Repository layout
 
```
hospital_vacuum_robot/
├── hospital_vacuum_robot/        # Python nodes
│   ├── diff_drive_kinematics.py  # odometry + odom->base_link TF
│   ├── auto_explorer.py          # simple forward/turn state machine
│   ├── obstacle_avoidance.py     # 5-sector reactive avoider
│   └── sterilization_controller.py  # UV-C safety interlock
├── launch/
│   ├── simulation.launch.py      # Gazebo + robot + kinematics + sterilizer
│   └── nav2.launch.py            # Nav2 servers + lifecycle manager
├── urdf/vacuum_robot.urdf.xacro  # robot model + Gazebo plugins
├── worlds/hospital_room.world    # simulation world
├── maps/hospital_map.{pgm,yaml}  # occupancy map for Nav2
├── config/
│   ├── nav2_params.yaml
│   └── slam_params.yaml
├── CMakeLists.txt
├── package.xml
├── setup.sh                      # WSL2 dependency installer
└── SETUP_GUIDE*.md               # setup walkthroughs
```
 
`build/`, `install/` and `log/` are colcon output and are not part of the source.
 
## Build
 
```bash
mkdir -p ~/ros2_ws/src
cp -r hospital_vacuum_robot ~/ros2_ws/src/
chmod +x ~/ros2_ws/src/hospital_vacuum_robot/hospital_vacuum_robot/*.py
 
cd ~/ros2_ws
source /opt/ros/jazzy/setup.bash
colcon build --packages-select hospital_vacuum_robot --symlink-install
source install/setup.bash
```
 
## Run
 
### 1. Start the simulation
 
```bash
ros2 launch hospital_vacuum_robot simulation.launch.py
```
 
This starts Gazebo, publishes the robot description, spawns the robot, and starts the kinematics and sterilizer nodes. Gazebo's topics are not bridged automatically by this launch file. If `/scan`, `/cmd_vel` or `/odom` are missing, start the `ros_gz_bridge` manually (see `SETUP_GUIDE_JAZZY.md`):
 
```bash
ros2 run ros_gz_bridge parameter_bridge /scan@sensor_msgs/msg/LaserScan
```
 
### 2. Drive the robot
 
Choose one:
 
```bash
# Manual
ros2 run teleop_twist_keyboard teleop_twist_keyboard
 
# Autonomous, reactive
ros2 run hospital_vacuum_robot obstacle_avoidance.py
ros2 run hospital_vacuum_robot auto_explorer
```
 
Run only one controller at a time, since they all publish to `/cmd_vel`.
 
### 3. UV-C sterilization
 
The robot must be stopped first.
 
```bash
ros2 topic pub /sterilize_on std_msgs/Bool "data: true" --once
ros2 topic pub /sterilize_on std_msgs/Bool "data: false" --once
ros2 topic echo /sterilize_status
```
 
### 4. Navigation (Nav2)
 
```bash
ros2 launch hospital_vacuum_robot nav2.launch.py
```
 
This starts the map server, planner, controller, smoother, behavior server, BT navigator, waypoint follower, velocity smoother and collision monitor, brought up in order by a lifecycle manager. Send goals from RViz (2D Goal Pose) or the `NavigateToPose` action.
 
## How it works
 
```
 Gazebo lidar ──/scan──► obstacle_avoidance / auto_explorer / Nav2
                                   │
                               /cmd_vel
              ┌────────────────────┼─────────────────────┐
              ▼                    ▼                     ▼
       Gazebo DiffDrive   diff_drive_kinematics   sterilization_controller
        (moves robot)     (/odom + odom→base_link)   (UV-C interlock)
```
 
### Nodes
 
| Node | Subscribes | Publishes | Purpose |
|---|---|---|---|
| `diff_drive_kinematics` | `/cmd_vel` | `/odom`, TF `odom→base_link` | Integrates commanded `v` and `ω` into an `(x, y, yaw)` pose at 50 Hz using midpoint integration |
| `auto_explorer` | `/scan` | `/cmd_vel` | Forward/turn state machine. Compares front, left and right clearances; turns toward the more open side |
| `obstacle_avoidance` | `/scan` | `/cmd_vel` | Five lidar sectors with "safe" (1.0 m) and "danger" (0.6 m) thresholds; scales speed and turn rate by proximity |
| `sterilization_controller` | `/sterilize_on`, `/cmd_vel` | `/sterilize_status` | Blocks UV-C while moving, auto-disables it if motion begins |
 
### Kinematics
 
Pose update per step, with `Δs = v·dt` and `Δθ = ω·dt`:
 
```
x   += Δs · cos(θ + Δθ/2)
y   += Δs · sin(θ + Δθ/2)
θ   += Δθ
```
 
Orientation is published as a yaw-only quaternion: `q = (0, 0, sin(θ/2), cos(θ/2))`.
 
### Frames
 
```
map ──(static)──► odom ──► base_link ──► left_wheel, right_wheel, caster,
                                         lidar_link, uvc_emitter
```
 
`base_footprint` sits above `base_link` in the URDF.
 
## License
 
MIT (see `package.xml`).
 
