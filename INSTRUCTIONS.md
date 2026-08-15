
## Environment

- Ubuntu 22.04
- PX4 SITL
- Gazebo
- X500 quadrotor

## Setup

```bash
cd ~/PX4-Autopilot
make px4_sitl gz_x500

## Flight Test
param set NAV_DLL_ACT 0
commander check
commander arm
commander takeoff
commander land
commander status

## Demo Video
https://youtu.be/K4UC0pjlYzg
