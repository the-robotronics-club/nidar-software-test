#flight test submisssion
-**canditate name:krishnanvaibhavrastogi
-**demo link:https://youtu.be/-L0DI1bM2_8

##enviroment and toolchain
-**os:** ubuntu 24.04.4 LTS codename:noble
-**simulator:** gazebo 
-**autopilot:** px4 sitl (px4-autopilot)
-**control interface:88 px4 interactive shell ("pxh")

#setup commands
```bash
# cd to home directory 
cd ~
git clone https://github.com/<your-github-username>/nidar-software-test
#(before that fork the repo)
cd nidar-software-test
#create and switch your branch
git checkout -b candidate/<your-github_username>
#istall px4 sitl and gazebo
sudo apt update && sudo apt upgrade -y
sudo apt install -y git cmake build-essential
#clone the px4 autopilot repo
cd ~
git clone --recursive https://github.com/PX4/PX4-Autopilot.git
#run the px4 ubuntu setup script
cd ~/PX4-Autopilot
bash ./Tools/setup/ubuntu.sh
#close the wsl

#run the px4 sitl
cd ~/PX4-Autopilot
make px4_sitl gz_x500 
#note this open the simultaion with no background

#install the missing pyhton build dependecies
/home/leofelix/.local/bin/python3.11 -m pip install --user --upgrade kconfiglib jinja2 empy jsonschema pyros-genmsg pyyaml toml future
cd ~/PX4-Autopilot
/home/leofelix/.local/bin/python3.11 -m pip install --user -r requirements.txt
#remove partial build file
rm -rf build/
#isntall the requiremnet from tools/setup directory
cd ~/PX4-Autopilot
uv pip install --python /home/leofelix/.local/bin/python3.11 -r Tools/setup/requirements.txt
#create and activated a virtual enviroment
cd ~/PX4-Autopilot
uv venv ~/px4_venv --python /home/leofelix/.local/bin/python3.11
source ~/px4_venv/bin/activate
#inside the virtual venv install the requirement
uv pip install -r Tools/setup/requirements.txt
uv pip install kconfiglib jinja2 empy jsonschema pyros-genmsg pyyaml toml future pymavlink psutil



#use command
cd ~/PX4-Autopilot
make px4_sitl gz_x500
commander check
commander takeoff
commander land
shutdown


#using the venv so use
source ~/px4_venv/bin/activate

##seitching off the warn[commander] arming denied AND OTHER things
-**EKF:**EXTENDED KALMAN FILTER
(BYPASS THE PRE FLIGHT ARMING CHECK)
param set COM_ARM_WO_GPS 1
param set COM_ARM_CHK_ENG 0
(above two line disable the strict arming check)
commander arm -f
commander takeoff
(above two line fprce arm and trigger takeoff)
param set NAV_RCL_ACT 0
param set COM_RCL_EXCEPT 4
param set NAV_DLL_ACT 0
param set COM_RC_IN_MODE 1
param show MIS_TAKEOFF_ALT
param set MIS-TAKEOFF_ALT 50.0


##CHANING THE BACKGROUND
PX4_GX_WORLD=baylands make px4_sitl gz_x500
(instead of baylands we can use runway ,windy,walls or default)
