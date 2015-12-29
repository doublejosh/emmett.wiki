There are several adjustments you may want to tweak, defaults are listed here.

| Variable           | Default |                                                                                  |
|:-------------------|:-------:|----------------------------------------------------------------------------------|
| `minPowerAngle`    |    3°   | The minimum angle where the motor power will turn on (absolute value).           |
| `maxPowerAngle`    |   20°   | The angle that sets the motor at top speed, above this is assumed a crash.       |
| `powerDelayAngle`  |    9°   | When stepping onboard, the angle range required to start the motor.              |
| `powerDelay`       |  1000ms | Time delay for the above wait period, rider must stay level to start.            |
| `powerOffDelay`    |  3000ms | Time delay when out of bounds to be considered crashed or resting.               |
| `maxTiltAngle`     |   33°   | The sideways angle that shuts off the motor immediately.
| `minThrottleVolts` |   0.3v  | Minimum throttle voltage level.                                                  |
| `maxThrottleVolts` |   4.7v  | Maximum throttle voltage level, top speed.                                       |
| `readDelay`        |   20ms  | Program running speed delay (ms).                                                |
