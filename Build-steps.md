Hill Valley wasn't built in a day.

#### Fabrication
1. Cut two rectangular tube sections. width: 5-7", height: 2", length: ~8" (tire to deck curve).
1. Cut side rails to length and drill bolt holes. length: ~20"
1. Drill axle hole in side rail. Lock washer recommended.
1. Assemble tubes, rail and motor. Spacers may be necessary for motor/tube width.
  * <a href="http://56.media.tumblr.com/fa29cc38847f8285b651b9fed7216bce/tumblr_o0ar74WFkw1v3scgqo1_1280.jpg" target="blank"><img src="http://56.media.tumblr.com/fa29cc38847f8285b651b9fed7216bce/tumblr_o0ar74WFkw1v3scgqo1_1280.jpg" width="350" valign="middle"></a>
1. Measure and cut deck hole for motor. Balance over centering.
  * <a href="http://56.media.tumblr.com/75e6b855220688c068df94ae68a819fe/tumblr_o0ar74WFkw1v3scgqo2_1280.jpg" target="blank"><img src="http://56.media.tumblr.com/75e6b855220688c068df94ae68a819fe/tumblr_o0ar74WFkw1v3scgqo2_1280.jpg" width="350" valign="middle"></a>
1. Drill/tap deck mount holes into tube.
1. Drill deck holes and mount.
1. Drill/mount charge input hole.
1. Wire charging input to BMS card (series charging only).

### Electronics
**[[Wiring Guide]]**

1. **Wire controller and sensors.**
  * Solder/wire Arduino on proto-board.
  * Solder/wire ADXL345 on proto-board.
  * Solder/wire DAC on proto-board.
  * Solder/wire relay on proto-board.
  * Test all +/- pins to avoid shorting components.
1. **Upload code.**
  * Upload Arduino firmware via USB.
  * Test wiring by opening the serial monitor to view debug data output.
1. **Connect motor.**
  * After connecting only power, phase and hall sensor wires-- connect the two self-learn wires together.  This will spin the motor for a sanity check.  [read more on self-learn](http://www.etotheipiplusone.net/?p=2373)
  * Next move on to the throttle and reverse wires.
  * As a bonus you can also use a three-position switch to take advantage of the controller's power-level adjust.
  * Test motor spinning with debug data running.
1. **Onboard power**
  * Split battery power and wire up 36v to 12v power adapter.
  * Wire to Arduino.
  * Disable debug and re-upload code.
  * Test controlling motor without USB.
1. **Allow charging**
  * Wire batteries to BMS card (series charging).
  * Wire BMS to charger, and motor/arduino (series charging).

-----

## Still todo
1. Spin motor on new controller.
1. BMS wiring.
1. Shorten motor power cord.
1. Wire power button.
1. Drill/mount power switch hole.
1. Trace/cut surface metal shape.
1. Cut grip tape.
1. Mount grip tape.
1. Cut ends off rectangular tubes.
1. Cut/mill/drill/mount end caps.

### Decoration
1. Wire/mount LED strips.
1. Wire 36v to 12v step-down.

### Bonus
1. Drill/wire/mount power adjust switch.
1. Drill/wire/mount voltage power meter.

## Trouble Shooting
* Always use a multi-meter to confirm no shorts between VCC and ground anywhere.
* Confirm the micro-controller pin you intend is connected to the sensor pin intended.
* Sanity test your motor by connecting the two "self-learn" wires, motor will spin if connected correctly; wires include: power, e-lock, and hall sensors.
* Each manufacturer's controller will respond to a different voltage range, adjust.