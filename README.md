# 🚗 Autonomous Electric Vehicle ("Sally") — LiDAR SLAM & Navigation2

An autonomous electric vehicle platform powered by **ROS 2**, **2D LiDAR SLAM (Cartographer)**, and the **Navigation2 (Nav2)** stack. This repository contains the ROS 2 workspace, launch configurations, RViz setups, TF tree snapshots, and generated occupancy grid maps (`my_map.pgm` / `my_map.yaml`) used for indoor and outdoor autonomous mapping, localization, and path planning.

---

## 📌 System Overview

The system bridges high-level autonomous navigation on a **Raspberry Pi 4** with low-level real-time motor and actuator control on an **Arduino Nano** over UART.

* **Mapping & Localization:** 2D LiDAR-based Simultaneous Localization and Mapping (Cartographer SLAM) generating 2D occupancy grids (`my_map.pgm`, `my_map.yaml`) alongside TF frame transformations (`Frames/`).
* **Autonomous Navigation:** ROS 2 **Navigation2 (Nav2)** stack handling global path planning, local obstacle avoidance, and waypoint following.
* **Hardware-Software Integration:** Bidirectional serial communication (`UART`) between the Raspberry Pi 4 (running ROS 2 nodes in C++/Python) and Arduino Nano for wheel odometry and closed-loop drive control (`control_node.cpp`).
* **Custom Electronics:** Multi-layer custom PCBs designed for power distribution, sensor interfacing, and embedded motor control.

---

## 🏗️ Hardware Architecture

| Subsystem | Component / Interface | Role |
| :--- | :--- | :--- |
| **Main Compute** | Raspberry Pi 4 (Ubuntu / ROS 2) | Runs LiDAR drivers, Cartographer SLAM, Nav2 stack, and control nodes |
| **Low-Level Controller** | Arduino Nano | Reads wheel encoders and drives motor controllers |
| **Perception** | 2D LiDAR (RPLIDAR A1) | Provides 360° laser scan data for SLAM and obstacle detection |
| **Communication** | UART Serial Interface | Transmits velocity commands (`cmd_vel`) and odometry feedback |
| **Power & Interconnect** | Custom Multi-Layer PCBs | Regulated power rails and clean signal routing |

---

## 📂 Repository Structure

```text
Autonomous-Electric-vehicle-For-Slam/
├── src/                  # ROS 2 packages (C++ & Python nodes, control_node.cpp, URDF)
├── launch/               # ROS 2 launch files for SLAM, Nav2, and hardware bringup
├── rvizz/                # Saved RViz2 configurations for visualizing scans, maps, and TF trees
├── Frames/               # Exported ROS 2 TF frame tree graphs (.gv and .pdf)
├── my_map.pgm            # Generated 2D occupancy grid map
├── my_map.yaml           # Map metadata (resolution, origin, occupancy thresholds)
└── build/ install/ log/  # Colcon workspace build artifacts
```

---

## 🚀 Getting Started

### Prerequisites
* **OS:** Ubuntu 22.04 LTS
* **Middleware:** ROS 2 Humble
* **Dependencies:**
  ```bash
  sudo apt update
  sudo apt install ros-humble-navigation2 ros-humble-nav2-bringup \
                   ros-humble-cartographer ros-humble-cartographer-ros \
                   ros-humble-tf2-tools
  ```

### Build the Workspace
```bash
git clone [https://github.com/nadahamed19/Autonomous-Electric-vehicle-For-Slam.git](https://github.com/nadahamed19/Autonomous-Electric-vehicle-For-Slam.git)
cd Autonomous-Electric-vehicle-For-Slam
colcon build --symlink-install
source install/setup.bash
```

### Running SLAM & Navigation
1. **Launch Robot Hardware & Sensors:**
   ```bash
   ros2 launch <package_name> <bringup_launch_file>.launch.py
   ```
2. **Start Mapping (SLAM) or Autonomous Navigation (Nav2):**
   ```bash
   ros2 launch <package_name> <slam_or_nav2_launch_file>.launch.py
   ```
3. **Visualize in RViz2:**
   Load the configuration file from the `rvizz/` directory to inspect live LiDAR scans, costmaps, planned trajectories, and the TF tree.

---

## 🔧 Calibration & Sim-to-Real Validation
* **TF Tree Verification:** Coordinate transforms (`map` → `odom` → `base_link` → `laser_frame`) were verified using `tf2_tools` (`view_frames`), archived in `Frames/`.
* **Sim-to-Real Tuning:** Odometry drift, inflation radii, and controller gains in `control_node.cpp` were iteratively tuned by comparing simulated trajectories against real-world test runs.

---

## 👥 Contributors
* **Nada Hamed Elsayed** — [@nadahamed19](https://github.com/nadahamed19)
* **Kareem Fady Barsom** — [@kemofady](https://github.com/kemofady)
