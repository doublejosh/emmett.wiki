This is an open-source effort to make a diy one-wheel, motion control, self-balancing, electric skateboard possible for myself and others.  Please help if you've always wanted a hoverboard and want even more to build your own.

Still problems to solve: https://github.com/doublejosh/emmett/issues

### Adjustment variables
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

-----

# [[Components]]

-----

### Prior Inspiration
Folks have been creating one-wheeled skateboard for a while. Here's some inspiration...

* http://www.robosys.co.uk
* https://www.youtube.com/watch?v=HGbbag9dklU
* http://www.instructables.com/id/Self-balancing-one-wheeled-electric-skateboard
* http://www.instructables.com/id/Easy-build-self-balancing-skateboardrobotsegway-/
* https://www.youtube.com/watch?v=gvztKXQTpoU
* https://www.youtube.com/watch?v=YHAjM-BpKJs
* http://www.redmaxmonowheel.co.uk/uniboard.html
* https://www.youtube.com/watch?v=eN2J8m_E0go
* https://www.youtube.com/watch?v=x3O2NkjJOlg
* https://www.youtube.com/watch?v=kSW7YXLCjqk
* https://www.youtube.com/watch?v=u-uUidBZEnM

Or you could buy one...

* [One-Wheel](http://rideonewheel.com) - $1500
* [S-Walker](http://www.s-walker.com/index.php/en/products/board) - $880
* ["Hoverboard"](http://hoverboard.com) - $3000 - $10,000

-----

Please share your favorite components!