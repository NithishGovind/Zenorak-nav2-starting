# Zenorak Autonomous Navigation Implementation Guide

## Overview

This guide walks through implementing **autonomous navigation with sensor fusion** for your Zenorak mobile robot. The system integrates:

- **Isaac ROS cuVSLAM**: Visual SLAM for global pose + loop closure correction
- **nvblox**: 3D mapping + ESDF/occupancy costmaps for obstacle avoidance
- **robot_localization EKF**: Fuses encoder odometry + visual odometry for robust local localization
- **Nav2**: Autonomous path planning + control

---

## Step 1: Create the Package

```bash
# Navigate to your workspace
cd ~/zenorak_ws/src

# Create the package
ros2 pkg create zenorak_autonomous_navigation --build-type ament_cmake --dependencies rclpy ament_cmake_python

# Navigate into it
cd zenorak_autonomous_navigation
```

## Step 2: Create Directory Structure

```bash
# Create necessary directories
mkdir -p launch config src maps

# Create __init__.py for Python modules
touch zenorak_autonomous_navigation/__init__.py
```

## Step 3: Add Files

### A. Copy Launch Files

Download/create the following launch files in `launch/`:
- `full_autonomy.launch.py` – Main orchestrator
- `sensor_fusion_ekf.launch.py` – EKF node
- `nav2_bringup.launch.py` – Nav2 setup

### B. Copy Configuration Files

Download/create the following in `config/`:
- `ekf_config.yaml` – EKF parameters (fuses encoder + visual odom)
- `nav2_params.yaml` – Nav2 planner/controller parameters
- `nvblox_zenorak.yaml` – nvblox 3D reconstruction parameters

### C. Copy Source Files

Copy `goal_handler_node.py` to `src/`

### D. Copy Package Metadata

Copy `package.xml` and `CMakeLists.txt` to the root

## Step 4: Create a Dummy Map (For Testing)

```bash
# Create maps directory
mkdir -p maps

# Create a simple map file for Nav2 (will be replaced by SLAM/Nvblox later)
cat > maps/dummy_map.yaml << 'EOF'
image: dummy_map.pgm
resolution: 0.05
origin: [0.0, 0.0, 0.0]
negate: 0
occupied_thresh: 0.65
free_thresh: 0.196
EOF

# Create a dummy PGM image (8x8 white image = empty map)
python3 << 'PYTHON'
import struct
# Write a simple PGM (text format)
width, height = 100, 100
with open('maps/dummy_map.pgm', 'w') as f:
    f.write('P5\n')
    f.write(f'{width} {height}\n')
    f.write('255\n')
    f.write('\x00' * (width * height))
PYTHON
```

## Step 5: Build the Package

```bash
cd ~/zenorak_ws
colcon build --packages-select zenorak_autonomous_navigation
source install/setup.bash
```

## Step 6: Verify Setup

Before running autonomy, verify each component individually:

### A. Verify RealSense + Isaac ROS cuVSLAM

```bash
# Terminal 1: Isaac ROS container
isaac-ros activate
cd /workspaces/isaac_ros-dev && source install/setup.bash

ros2 launch isaac_ros_visual_slam isaac_ros_visual_slam_realsense.launch.py

# Terminal 2: Check topics
ros2 topic list | grep visual_slam
ros2 topic echo /visual_slam/tracking/odometry
```

**Expected**: See odometry publishing with smooth pose updates.

### B. Verify Encoder Odometry

```bash
# From your main ROS environment
ros2 launch zenorak_ros2_control launch_robot.launch.py

# In another terminal
ros2 topic echo /diff_cont/odom
```

**Expected**: See odometry messages when robot moves.

### C. Test EKF Fusion in Isolation

```bash
# Launch EKF only (requires both odometry sources)
ros2 launch zenorak_autonomous_navigation sensor_fusion_ekf.launch.py

# Check fused output
ros2 topic echo /odometry/filtered
```

**Expected**: Smooth odometry combining both sources.

### D. Verify TF Tree

```bash
# Should show: map -> odom -> base_link (+ camera frames)
ros2 run tf2_tools view_frames
# This generates frames.pdf
```

**Expected**: Complete transform chain from map to base_link.

## Step 7: Launch Full Autonomy Stack

### Option A: Inside Isaac ROS Docker (for VSLAM + nvblox)

```bash
# Terminal 1: Isaac ROS container
isaac-ros activate
cd /workspaces/isaac_ros-dev && source install/setup.bash

# Launch nvblox + cuVSLAM
ros2 launch nvblox_examples_bringup realsense_example.launch.py

# In another container terminal, launch EKF + Nav2
# (from your host workspace)
cd ~/zenorak_ws && source install/setup.bash
ros2 launch zenorak_autonomous_navigation sensor_fusion_ekf.launch.py
ros2 launch zenorak_autonomous_navigation nav2_bringup.launch.py
```

### Option B: Combined Launch File (Recommended)

Once all pieces work, use the unified launch:

```bash
ros2 launch zenorak_autonomous_navigation full_autonomy.launch.py run_rviz:=true
```

**Note**: This requires both Isaac ROS and your main workspace to be available (e.g., via symlink or shared volume in Docker).

## Step 8: Send Navigation Goals

### Method 1: RViz "Nav2 Goal" Button

1. Open RViz (should open automatically with launch)
2. Click **"Nav2 Goal"** button (top toolbar)
3. Click on the map to set goal location
4. Robot should plan and navigate autonomously

### Method 2: Python Script

```bash
ros2 run zenorak_autonomous_navigation goal_handler_node.py
```

Or programmatically:

```python
#!/usr/bin/env python3
import rclpy
from zenorak_autonomous_navigation.goal_handler_node import GoalHandler

rclpy.init()
handler = GoalHandler()

# Send to (2.0 m, 1.5 m) facing 45 degrees
handler.send_goal(x=2.0, y=1.5, theta_degrees=45.0)

rclpy.spin(handler)
```

### Method 3: CLI Command

```bash
ros2 action send_goal /navigate_to_pose nav2_msgs/action/NavigateToPose \
  'pose: {
    header: {frame_id: "map"},
    pose: {
      position: {x: 1.5, y: 1.0, z: 0.0},
      orientation: {x: 0.0, y: 0.0, z: 0.0, w: 1.0}
    }
  }'
```

## Step 9: Monitor & Tune

### Check Odometry Fusion

```bash
# Monitor raw vs fused odometry
ros2 topic echo /diff_cont/odom
ros2 topic echo /visual_slam/tracking/odometry
ros2 topic echo /odometry/filtered
```

**Goal**: `/odometry/filtered` should be smooth and consistent with both sources.

### Monitor VSLAM Poses

```bash
# Check if VSLAM is publishing map->base_link (global correction)
ros2 topic echo /visual_slam/tracking/slam_path
```

**Goal**: Path should form a consistent map even after loop closures.

### Monitor Costmaps

```bash
# Check local and global costmaps
ros2 topic echo /local_costmap/costmap
ros2 topic echo /global_costmap/costmap
```

**Goal**: Obstacles should appear in costmap as robot moves.

### Visualize in RViz

Open RViz and add:
1. **Map**: `/map` (from Nav2)
2. **Path**: `/plan` (from Nav2 planner)
3. **Local Costmap**: `/local_costmap/costmap`
4. **Global Costmap**: `/global_costmap/costmap`
5. **Odometry**: `/odometry/filtered` (as arrows/path)
6. **TF**: Transform tree (base_link, odom, map, camera frames)
7. **RvizVisualTools**: Navigation goal markers

## Step 10: Troubleshooting

### Issue: "No odometry received" in EKF

**Solution**: 
- Verify `/diff_cont/odom` and `/visual_slam/tracking/odometry` are publishing
- Check frame_ids match (should be `base_link` as child frame)

```bash
ros2 topic info /diff_cont/odom
ros2 topic info /visual_slam/tracking/odometry
```

### Issue: "No map frame" in Nav2

**Solution**:
- Ensure cuVSLAM is publishing map->base_link transform
- Check RViz fixed frame is set to `map`

```bash
ros2 run tf2_tools view_frames
```

### Issue: Robot not moving when goal sent

**Solution**:
1. Check Nav2 is active: `ros2 service list | grep nav2`
2. Verify `/cmd_vel` is being published: `ros2 topic echo /cmd_vel`
3. Check robot controller is listening: `ros2 topic echo /diff_cont/cmd_vel_unstamped`
4. Verify TF chain is complete: map->odom->base_link

### Issue: Slow or jerky motion

**Solution**:
- Tune EKF process noise in `ekf_config.yaml`
- Lower process noise if too jerky (trusts measurements more)
- Increase if too drift-prone (trusts model more)
- Reduce Nav2 controller frequency if CPU-bound

### Issue: VSLAM loses tracking

**Solution**:
- Ensure RealSense cameras are well-exposed (infrared + color)
- Avoid featureless walls/bright sunlight
- Check camera calibration files are present
- Lower feature tracking thresholds in cuVSLAM config

## Step 11: Production Tuning

Once autonomy works, tune these parameters:

### EKF Tuning (in `ekf_config.yaml`)

```yaml
# Increase process_noise if encoder/VO drift is significant
# Decrease if fused output is too noisy
process_noise_covariance:
  [..., 0.5, ...] # Roll/pitch noise (conservative for planar robot)
  [..., 0.1, ...] # Yaw velocity noise (adjust based on turns)

# odom0_config: Trust encoder more (all `true`)
# odom1_config: Trust VO less (only positions/yaw, no velocities)
```

### Nav2 Planner Tuning (in `nav2_params.yaml`)

```yaml
FollowPath:
  desired_linear_vel: 0.3      # Max forward speed
  lookahead_dist: 0.6          # How far ahead to look
  rotate_to_heading_angular_vel: 1.8  # Rotation speed
  use_velocity_scaled_lookahead_dist: true  # Adaptive lookahead
```

### Costmap Tuning

```yaml
inflation_radius: 0.55         # Safety margin around obstacles
obstacle_max_range: 2.5        # How far to detect obstacles
resolution: 0.05               # Grid cell size (smaller = slower)
```

---

## Appendix: File Checklist

```
zenorak_autonomous_navigation/
├── launch/
│   ├── full_autonomy.launch.py              ✓
│   ├── sensor_fusion_ekf.launch.py           ✓
│   └── nav2_bringup.launch.py                ✓
├── config/
│   ├── ekf_config.yaml                       ✓
│   ├── nav2_params.yaml                      ✓
│   └── nvblox_zenorak.yaml (optional)
├── src/
│   └── goal_handler_node.py                  ✓
├── maps/
│   ├── dummy_map.pgm
│   └── dummy_map.yaml
├── zenorak_autonomous_navigation/
│   └── __init__.py                           (empty)
├── package.xml                               ✓
├── CMakeLists.txt                            ✓
└── README.md
```

---

## Key Topics & Frames Summary

| Component | Output Topic | Output Frame | Purpose |
|-----------|--------------|--------------|---------|
| RealSense | `/camera/infra1/image_rect_raw`, `/camera/depth/image_rect_raw` | `camera_*_optical_frame` | Raw sensor data |
| cuVSLAM | `/visual_slam/tracking/odometry`, `/visual_slam/tracking/slam_path` | `map` → `base_link` | Global SLAM pose |
| EKF | `/odometry/filtered`, TF `odom` → `base_link` | `odom` | Fused local odometry |
| nvblox | `/nvblox_node/static_map_slice`, `/nvblox_node/mesh` | `map` | 3D reconstruction + costmap |
| Nav2 | `/plan`, `/cmd_vel` | `map` | Path plan + velocity commands |

---

## Next Steps

1. **Test with known environment**: Drive robot slowly while VSLAM builds map
2. **Validate loop closure**: Return to start position; check if pose snaps back
3. **Autonomous traverse**: Send goal; robot should navigate while avoiding obstacles
4. **Record maps**: Use `ros2 service call /nvblox_node/save_ply` to save 3D reconstruction
5. **Iterate tuning**: Adjust EKF/Nav2 params based on real-world performance

---

**Good luck with your autonomous robot! 🤖**
