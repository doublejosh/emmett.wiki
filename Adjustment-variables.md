There are several adjustments you may want to tweak, defaults are listed here.

| Variable           |                                                                                  |
|:-------------------|----------------------------------------------------------------------------------|
| `minPowerAngle`    | The minimum angle where the motor power will turn on (absolute value).           |
| `maxPowerAngle`    | The angle that sets the motor at top speed, above this is assumed a crash.       |
| `powerDelayAngle`  | When stepping onboard, the angle range required to start the motor.              |
| `powerDelay`       | Time delay for the above wait period, rider must stay level to start.            |
| `powerOffDelay`    | Time delay when out of bounds to be considered crashed or resting.               |
| `maxTiltAngle`     | The sideways angle that shuts off the motor immediately.                         |
| `minThrottleVolts` | Minimum throttle voltage level.                                                  |
| `maxThrottleVolts` | Maximum throttle voltage level, top speed.                                       |
| `readDelay`        | Program running speed delay (ms).                                                |
