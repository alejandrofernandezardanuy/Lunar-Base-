# Lunar Base · Robotics Projects

Interactive 3D portfolio of Alejandro Fernández Ardanuy: a glass geodesic dome on the Moon where each exhibit shows a real robot model running its project.

**Live:** https://alejandrofernandezardanuy.github.io/lunar-base/

## Exhibits
- **G1 · Pose Tracking:** RL policy for the Unitree G1 to walk to an ArUco-marked goal (mjlab, PPO, sim-to-real)
- **G1 · Video to Humanoid:** phone video to G1 motion (GVHMR + PBHC retargeting, RL motion imitation)
- **UR3e · Pick & Place:** palletizing over TCP with URScript and an OnRobot RG2 gripper
- **TurtleBot3 · Autonomous Navigation:** ROS 2, Bug2 obstacle avoidance, LiDAR docking
- **Curriculum vitae:** at the central hologram

## Controls
WASD to move · mouse or arrow keys to look · Shift to run · E to open a project · Esc to pause. On mobile: left joystick to move, drag on the right to look.

## Tech
Three.js (WebGL), HDR rendering with bloom and ACES tone mapping, procedural terrain and sky, real robot models converted from MuJoCo Menagerie (Unitree G1), Universal Robots ROS 2 description (UR3e) and ROBOTIS (TurtleBot3). Leaf textures from ez-tree (MIT).
