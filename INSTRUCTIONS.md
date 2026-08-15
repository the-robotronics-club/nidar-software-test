# PX4 SITL Flight Test — Takeoff → Hover → Land

## Setup
## Flight Sequence 
(Vehicle hovers automatically at default takeoff altitude)
## Additional: Go To Location (via QGroundControl)
- Opened QGC Actions menu → Go To Location → clicked target point on map → confirmed
- Vehicle navigated autonomously to the selected point and held position

## Notes
- QGC intermittently showed a stale "GCS connection lost" warning on launch despite a healthy MAVLink link (`mavlink status` showed 0% packet loss). Running `arm -f` triggers PX4's commander state machine to refresh and clears the stale flag — a WSL2/SITL timing quirk, not an actual disconnect.
-I also used QGround control for making the drone move from one postition to other and land there;
So i did;-
  1. takeoff
  2. hover 
  3. move the drone from one position to other using qground control
  4. then making the drone land at the destination.
## Demo Video
[Watch here](https://drive.google.com/file/d/1jNjzLVlqngRDYE6AP0C6WaCTj8YPntl4/view?usp=sharing)

