# PX4 SITL + Gazebo — Setup & Flight Test Instructions

## Demo Video
https://drive.google.com/file/d/140UnBFFMHxS7N4-Au0p0GsGl0t0Z0jBP/view?usp=sharing

## Environment
- Windows host running WSL2 (Ubuntu 24.04)
- Host RAM: 8 GB (WSL2 memory capped to manage load)

## Setup Steps

### 1. Install WSL2 + Ubuntu 24.04
```powershell
wsl --install -d Ubuntu-24.04
```
Reboot if prompted, launch Ubuntu 24.04 once from the Start menu, and set a UNIX username/password.

### 2. Cap WSL2 memory usage
Created `C:\Users\<you>\.wslconfig` on the Windows side:
[wsl2]
memory=6GB
swap=2GB

Applied it:
```powershell
wsl --shutdown
```
Then reopened the Ubuntu terminal.

### 3. Update Ubuntu + base tools
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y git curl build-essential
```

### 4. Install ROS 2 Jazzy
```bash
sudo apt install -y locales
sudo locale-gen en_US en_US.UTF-8
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
export LANG=en_US.UTF-8

sudo apt install -y software-properties-common
sudo add-apt-repository universe
sudo apt update && sudo apt install -y curl

sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(. /etc/os-release && echo $UBUNTU_CODENAME) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null

sudo apt update
sudo apt install -y ros-jazzy-desktop ros-dev-tools

echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

### 5. Install PX4 + Gazebo
```bash
cd ~
git clone https://github.com/PX4/PX4-Autopilot.git --recursive
bash ./PX4-Autopilot/Tools/setup/ubuntu.sh --no-nuttx
```
`--no-nuttx` skips the ARM cross-compiler toolchain since it isn't needed for simulation-only work — saves build time and disk space.

Restarted WSL to pick up new group memberships and environment changes:
```powershell
wsl --shutdown
```
Then reopened Ubuntu.

### 6. Build and run PX4 SITL with Gazebo
```bash
cd ~/PX4-Autopilot
make px4_sitl gz_x500 -j2
```
`-j2` limits parallel build jobs to avoid spiking RAM on an 8 GB host. Gazebo's window renders on the desktop via WSLg, alongside the PX4 `pxh>` console.

### 7. Run the flight test
In the `pxh>` console:
commander takeoff
commander land

## Flight Sequence Demonstrated
Takeoff → Hover → Land, executed via PX4 shell commands against PX4 SITL with the Gazebo `x500` model, as shown in the linked video (Gazebo viewport + PX4 telemetry console visible throughout).
