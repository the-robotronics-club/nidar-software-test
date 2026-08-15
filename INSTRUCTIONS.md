# PX4 + Gazebo Setup and Flight Test

## Environment

* Ubuntu 22.04
* PX4 SITL
* Gazebo
* X500 quadrotor

## 1. Clone PX4

Clone the PX4-Autopilot repository with its submodules:

```bash
git clone https://github.com/PX4/PX4-Autopilot.git --recursive
cd PX4-Autopilot
```

## 2. Install PX4 Dependencies

Run the official PX4 setup script:

```bash
bash ./Tools/setup/ubuntu.sh
```

Restart the computer after the setup script completes if prompted.

## 3. Start PX4 SITL with Gazebo

Navigate to the PX4-Autopilot directory:

```bash
cd ~/PX4-Autopilot
```

Start the X500 simulation:

```bash
make px4_sitl gz_x500
```

This starts PX4 SITL and Gazebo with the X500 quadrotor.

## 4. Configure the GCS Data-Link Failsafe for the Test

If the PX4 preflight check reports that there is no connection to a Ground Control Station, run the following command in the PX4 console:

```text
param set NAV_DLL_ACT 0
```

## 5. Flight Test

After PX4 and Gazebo are running, execute:

```text
commander takeoff
```

Allow the vehicle to hover for several seconds.

Then execute:

```text
commander land
```

The expected sequence is:

```text
Takeoff → Hover → Land
```

## 6. Demo Video

The video demonstrates PX4 SITL running with Gazebo and the X500 performing the required takeoff, hover, and landing sequence.

[YouTube demo video]: https://www.youtube.com/watch?v=kezh52Ybcog

## 7. Reproduction Summary

A complete reproduction of the test is:

```bash
cd ~/PX4-Autopilot
make px4_sitl gz_x500
```

Then, in the PX4 console:

```text
param set NAV_DLL_ACT 0
commander takeoff
commander land
```
