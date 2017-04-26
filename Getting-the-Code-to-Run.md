### Dependencies

- pid (ros package: `sudo apt-get install ros-indigo-pid`)
- cv_camera (ros package: `sudo apt-get install ros-indigo-cv-camera`)
- apriltags_ros (ros package: clone from [github repository](https://github.com/RIVeR-Lab/apriltags_ros) )
- mavros (ros package: `sudo apt-get install ros-indigo-mavros*`)

### Pixhawk Settings:

- APM version 3.3 or higher
- setup telem2:
  - SERIAL2_PROTOCOL = 1 (the default) to enable MAVLink on the serial port.
  - SERIAL2_BAUD = 921 so the Pixhawk can communicate with the RPi at 921600 baud.
  - LOG_BACKEND_TYPE = 3 if you are using APSync to stream the dataflash log files to the RPi