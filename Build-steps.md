Hill Valley wasn't built in a day.

#### Fabrication
1. **Frame and housing**
  * Cut two rectangular tube sections. Tube-- width: 5-7", height: 2", think: 0.125". Cuts-- length: ~8" (tire to deck curve).
  * Cut side rails to length and drill bolt holes. length: ~20"
  * Drill axle hole in side rail. Lock washer recommended.
  * Assemble tubes, rail and bolt motor. Spacers may be necessary for motor axle vs tube width.
  * <a href="http://56.media.tumblr.com/fa29cc38847f8285b651b9fed7216bce/tumblr_o0ar74WFkw1v3scgqo1_1280.jpg" target="blank"><img src="http://56.media.tumblr.com/fa29cc38847f8285b651b9fed7216bce/tumblr_o0ar74WFkw1v3scgqo1_1280.jpg" width="350" valign="middle"></a>
1. **Board desk**
  * Measure and cut deck hole for motor. Drill 4 holes and use jigsaw. Chose balance over centering, motor likely has lop-sided weight.
  * <a href="http://56.media.tumblr.com/75e6b855220688c068df94ae68a819fe/tumblr_o0ar74WFkw1v3scgqo2_1280.jpg" target="blank"><img src="http://56.media.tumblr.com/75e6b855220688c068df94ae68a819fe/tumblr_o0ar74WFkw1v3scgqo2_1280.jpg" width="350" valign="middle"></a>
  * Drill deck mount holes down through board into tube. Tap holes to avoid bolt nuts on the inside of tube. Cut bolts to length.
1. **Mount electronics**
  * Drill hole for power button and mount.
  * On-board series charging--
    * Drill charger input hole and mount XLR or other heavy duty 2-3 pin input.
    * Wire charging input to BMS card (series charging only).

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
1. BMS wiring.
1. Shorten motor power cord.
1. Wire power button.
1. Drill/mount power switch hole.
1. Cut surface metal shape.
1. Cut grip tape.
1. Mount grip tape.
1. Cut ends off rectangular tubes.
1. Cut/mill/drill/mount end caps.

-----

### Decoration
1. Wire/mount LED strips.
1. Wire 36v to 12v step-down.

### Bonus
1. Drill/wire/mount power adjust switch.
1. Drill/wire/mount voltage power meter.
1. Measure/cut PVC end protectors.

# Trouble Shooting
**Always first**
* Use a multi-meter to confirm no shorts between VCC and ground anywhere.
* Confirm the micro-controller pin is connected to the sensor pin intended.

**Tilt angle is not level**
  * Accelerometer manufacturing varies quite a bit. Change the `angleAdjust` and `tiltAdjust` variables to match the chip you have. Set it against a level table and use the serial monitor to see the data and discover the adjustment required.

**The motor just will not spin.**
  * Sanity test your motor by connecting the two "self-learn" wires, motor will spin if connected correctly. Wires include input: power, and output: phased power, e-lock, and hall sensors.

**Throttle isn't making the wheel spin.**
  * Each manufacturer's controller will respond to a different voltage range. Adjust the min and max voltage variables.

**Immediately crashes in serial monitor, can be traced to the writeData() function.**
  * If your accelerometer board was exposed to excess power and shorted out, it won't be able to communicate and will kill the program during setup.