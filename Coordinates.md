None of this is confirmed, it's based on my observations which could be wrong:

### Drone Coordinates:
coordinates from the fcu and fcu_utm tf frames:

| test | test |
| --- | --- |
| forward | +x |
| left | +y |
| up | +z |

### Local Coordinates:
Local coordinate system within which the drone orients itself:

| --- | --- |
| east | +x |
| north | +y |
| up | +z |

### Camera Coordinates:
coordinate system of the camera according to apriltags_ros

| --- | --- |
| right | +x |
| down | +y |
| normal | +z |