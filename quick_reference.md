# Zenorak Autonomous Navigation - Quick Reference

## One-Command Full Stack Launch

```bash
# Requires both Isaac ROS and main workspace available
ros2 launch zenorak_autonomous_navigation full_autonomy.launch.py run_rviz:=true
```

## Component-by-Component Launch (Parallel Terminals)

### Terminal 1: Isaac ROS Container (VSLAM + nvblox)
```bash
isaac-ros activate
cd /workspaces/isaac_ros-dev && source install/setup.bash
ros2 launch nvblox_examples_bringup realsense_example.launch.py
```

### Terminal 2: Main Workspace (Robot Control + EKF)
```bash
cd ~/zenorak_ws && source install/setup.bash
ros2 launch zenorak_ros2_control launch_robot.launch.py
```

### Terminal 3: Main Workspace (Sensor Fusion + Nav2)
```bash
cd ~/zenorak_ws && source install/setup.bash
ros2 launch zenorak_autonomous_navigation sensor_fusion_ekf.launch.py
ros2 launch zenorak_autonomous_navigation nav2_bringup.launch.py
```

### Terminal 4: Visualization
```bash
cd ~/zenorak_ws && source install/setup.bash
rviz2 -d install/zenorak_autonomous_navigation/share/zenorak_autonomous_navigation/launch/rviz_config.rviz
```

---

## Send Goals to Robot

### Method 1: RViz UI (Easiest)
1. RViz opens automatically
2. Click **"Nav2 Goal"** button (top toolbar)
3. Click on map to set destination
4. Robot navigates autonomously

### Method 2: Python Node
```bash
ros2 run zenorak_autonomous_navigation goal_handler_node.py
```

### Method 3: CLI
```bash
ros2 action send_goal /navigate_to_pose nav2_msgs/action/NavigateToPose \
  'pose: {header: {frame_id: "map"}, pose: {position: {x: 2.0, y: 1.5, z: 0.0}, orientation: {x: 0.0, y: 0.0, z: 0.0, w: 1.0}}}'
```

---

## Save Generated Maps & SLAM Data

### Save 3D Mesh (for viewing in MeshLab/CloudCompare)
```bash
ros2 service call /nvblox_node/save_ply nvblox_msgs/srv/FilePath \
  "{file_path: '/home/user/my_map.ply'}"
```

### Save Full nvblox Map (reloadable)
```bash
ros2 service call /nvblox_node/save_map nvblox_msgs/srv/FilePath \
  "{file_path: '/home/user/my_map.nvblx'}"
```

### Load Previously Saved Map
```bash
ros2 service call /nvblox_node/load_map nvblox_msgs/srv/FilePath \
  "{file_path: '/home/user/my_map.nvblx'}"
```

---

## Monitor Key Topics

### Odometry Sources
```bash
# Encoder odometry
ros2 topic echo /diff_cont/odom

# Visual odometry (from VSLAM)
ros2 topic echo /visual_slam/tracking/odometry

# Fused output (use this in Nav2)
ros2 topic echo /odometry/filtered
```

### SLAM & Mapping
```bash
# VSLAM poses
ros2 topic echo /visual_slam/tracking/slam_path

# 3D mesh visualization
ros2 topic hz /nvblox_node/mesh

# Occupancy grid for planning
ros2 topic hz /nvblox_node/static_occupancy_grid
```

### Navigation
```bash
# Planned path
ros2 topic echo /plan

# Velocity commands sent to robot
ros2 topic echo /cmd_vel

# Robot actual velocity feedback
ros2 topic echo /diff_cont/odom
```

---

## Check System Health

### Verify All Nodes Running
```bash
ros2 node list | grep -E "ekf|nav|slam|nvblox"
```

### Verify Key Topics Available
```bash
ros2 topic list | grep -E "odometry|odom|visual_slam|nvblox"
```

### View Transform Tree
```bash
ros2 run tf2_tools view_frames
# Generates frames.pdf in current directory
```

### Check Service Status
```bash
ros2 service list | grep -E "navigate|nvblox"
```

### Monitor Resource Usage
```bash
ros2 pkg executables rclpy | xargs -I {} bash -c 'echo {} && ros2 node info /{} 2>/dev/null || true'
```

---

## Common Issues & Quick Fixes

| Issue | Check | Fix |
|-------|-------|-----|
| "No odometry in EKF" | Are `/diff_cont/odom` and `/visual_slam/tracking/odometry` publishing? | Launch robot + VSLAM separately; verify topics exist |
| "No map frame in Nav2" | Is cuVSLAM publishing map→base_link? | Check `/visual_slam/tracking/slam_path` is publishing |
| "Robot not moving" | Is `/cmd_vel` being published? | Check Nav2 action server: `ros2 action list` |
| "Jerky motion" | EKF fused output oscillating? | Increase EKF process_noise in ekf_config.yaml |
| "Drifting during long traverse" | Is VSLAM loop closure working? | Check `/visual_slam/status` for loop closures |
| "Obstacles not detected" | Are depth images reaching costmap? | Verify `/camera/depth/image_rect_raw` topic |

---

## Key Parameters to Tune

### EKF (in `config/ekf_config.yaml`)
- **frequency**: How often to update (30 Hz default)
- **process_noise_covariance**: Trust measurements vs. motion model
- **odom0_config**: Which encoder odom fields to use (positions/velocities/yaw)
- **odom1_config**: Which VSLAM odo fields to use (typically just pose, not velocities)

### Nav2 (in `config/nav2_params.yaml`)
- **desired_linear_vel**: Max forward speed (m/s)
- **lookahead_dist**: How far ahead planner looks
- **inflation_radius**: Safety margin around obstacles (meters)
- **max_lookahead_dist**: Maximum lookahead for curved paths

### nvblox (set in launch arguments)
- **voxel_size**: 3D grid cell size (default 0.05 m)
- **esdf_mode**: "2d" for planar robot (faster)
- **enable_ground_constraint_in_odometry**: Set true if on flat ground

---

## Build & Install from Source

```bash
# Navigate to workspace
cd ~/zenorak_ws

# Build (includes all dependencies)
colcon build --packages-select zenorak_autonomous_navigation

# Source
source install/setup.bash

# Verify installation
ros2 pkg prefix zenorak_autonomous_navigation
```

---

## Folder Structure Checklist

```
~/zenorak_ws/src/zenorak_autonomous_navigation/
├── launch/
│   ├── full_autonomy.launch.py
│   ├── sensor_fusion_ekf.launch.py
│   └── nav2_bringup.launch.py
├── config/
│   ├── ekf_config.yaml
│   ├── nav2_params.yaml
│   └── nvblox_zenorak.yaml (optional)
├── src/
│   └── goal_handler_node.py
├── maps/
│   ├── dummy_map.yaml
│   └── dummy_map.pgm
├── zenorak_autonomous_navigation/
│   └── __init__.py
├── package.xml
├── CMakeLists.txt
└── README.md
```

---

## Typical Workflow

1. **Setup**: Create package structure, copy files
2. **Build**: `colcon build --packages-select zenorak_autonomous_navigation`
3. **Verify Components**: Test RealSense, VSLAM, encoder odom separately
4. **Fuse**: Launch EKF, check `/odometry/filtered` output
5. **Navigate**: Launch Nav2, click RViz goal button
6. **Save**: Export map via `ros2 service call /nvblox_node/save_ply`
7. **Tune**: Adjust EKF/Nav2 params based on performance
8. **Production**: Run `full_autonomy.launch.py` for end-to-end autonomy

---

## Emergency Stop

```bash
# Immediate motor shutdown
ros2 topic pub /diff_cont/cmd_vel_unstamped geometry_msgs/msg/Twist "{linear: {x: 0.0, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.0}}"

# Or kill all nodes
killall ros2
```

---

## Contact & Resources

- **Isaac ROS Docs**: https://nvidia-isaac-ros.github.io/
- **Nav2 Docs**: https://docs.nav2.org/
- **robot_localization**: http://wiki.ros.org/robot_localization
- **ROS 2 Humble**: https://docs.ros.org/en/humble/

