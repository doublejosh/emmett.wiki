The entire ride experience is controlled via accelerometer, motor on/off and speed. There are several adjustments you may want to tweak as you learn or improve the defaults.

| Variable           |                                                                                  |
|:-------------------|----------------------------------------------------------------------------------|
| `minPowerAngle`    | The minimum angle where the motor power will turn on. Level glide zone.          |
| `maxPowerAngle`    | The angle where the throttle is highest, above this begins the crash delay.      |
| `powerDelayAngle`  | When stepping onboard, the angle range required to start the motor.              |
| `powerDelay`       | Time window for activating the motor. Rider must stay level to start.            |
| `powerOffDelay`    | Time delay when out-of-bounds off is considered crashed or resting.              |
| `maxTiltAngle`     | The sideways angle that shuts off the motor immediately.                         |
| `minThrottleVolts` | Minimum throttle voltage level.                                                  |
| `maxThrottleVolts` | Maximum throttle voltage level, top speed.                                       |
| `pitchAdjust`      | Forward-back angle offset to calibrate accelerometer.                            |
| `rollAdjust`       | Sideways roll angle offset to calibrate accelerometer.                           |
| `readDelay`        | Program running speed delay.                                                     |
