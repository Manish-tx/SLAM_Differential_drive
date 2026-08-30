# SLAM Differential Drive

This repository contains a ROS 2 Humble project for a differential-drive robot simulated in Gazebo Classic with an RPLIDAR sensor and SLAM support using slam_toolbox. The robot model is defined in URDF/Xacro, and the launch files are set up to spawn the robot in simulation and run SLAM.

## Features

- Differential-drive robot model with left and right wheels
- Caster wheel support
- RPLIDAR sensor mounted on the robot body
- Gazebo Classic simulation setup
- URDF/Xacro-based robot description
- SLAM launch configuration using slam_toolbox
- ROS 2 package layout compatible with colcon

## Project Structure

```text
SLAM_Differential_drive/
├── src/
│   └── robot_mapping/
│       ├── CMakeLists.txt
│       ├── package.xml
│       ├── launch/
│       │   ├── sim_launch.py
│       │   └── slam/
│       │       └── slam_toolbox.launch.py
│       ├── urdf/
│       │   └── robot.urdf.xacro
│       └── ...
├── build/
├── install/
├── log/
├── README.md
└── .gitignore
```

## Requirements

Before building and running the project, make sure the following are installed:

- Ubuntu 22.04 or compatible Linux environment
- ROS 2 Humble
- Gazebo Classic with gazebo_ros package
- slam_toolbox
- colcon
- xacro and robot_state_publisher
- Python 3

## Setup

1. Open a terminal and source ROS 2:

```bash
source /opt/ros/humble/setup.bash
```

2. Navigate to the repository root:

```bash
cd SLAM_Differential_drive
```

3. Build the workspace:

```bash
colcon build --symlink-install
```

4. Source the workspace:

```bash
source install/setup.bash
```

## Running the Simulation

Start the Gazebo simulation and robot spawn:

```bash
ros2 launch robot_mapping sim_launch.py
```

This launch file will:

- publish the robot description using robot_state_publisher
- launch Gazebo Classic
- spawn the robot model into Gazebo

Launch SLAM separately:

```bash
ros2 launch robot_mapping slam_toolbox.launch.py
```

This starts the slam_toolbox node to process LiDAR scans and build a map.

## Robot Model

The robot is defined in:

- src/robot_mapping/urdf/robot.urdf.xacro

The URDF includes:

- base link
- two driven wheels
- one caster wheel
- fixed RPLIDAR mount
- Gazebo laser plugin exposing a /scan topic

## Topics

The ROS nodes use common topics such as:

- /scan for LiDAR data
- /tf and /tf_static for robot transforms
- /robot_description for URDF publishing

## Notes

- The package name is robot_mapping and is configured in src/robot_mapping/package.xml.
- The launch setup is designed for simulation, not a physical robot hardware setup.
- If Gazebo or SLAM packages are missing, install them with the ROS 2 package manager before building.

## Typical Workflow

1. Source ROS 2 and the workspace.
2. Build the package with colcon.
3. Run the simulation launch file.
4. Run the SLAM launch file.
5. Move the robot in Gazebo or provide teleop input to generate a map.

## License

This project is distributed under the MIT license as declared in the package metadata.
