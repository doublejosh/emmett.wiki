Hill Valley wasn't built in a day.

#### Fabrication
1. Cut two rectangular tube sections. width: 5-7", height: 2", length: ~10" (tire to deck curve).
1. Cut side rails to length and drill bolt holes. length: ~22"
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
1. Solder/wire Arduino on proto-board. Don't forget to solder/wire A4 and A5 before mounting.
1. Solder/wire ADXL345 on proto-board.
1. Solder/wire DAC on proto-board.
1. Solder/wire relay on proto-board.
1. Upload Arduino firmware via USB. First test +/- pins to avoid shorting components.
  * [How to Install FTDI Drivers](https://learn.sparkfun.com/tutorials/how-to-install-ftdi-drivers) - required for USB upload
1. Wire 36v to 12v power adapter and split from main motor power.
1. Connect motor: 3 phase wires, 5 hall sensor wires, 2 throttle wires, reverse relay.
1. Wire batteries to BMS card (series charging).
1. Wire BMS to charger, and motor/arduino (series charging).

#### [[Wiring Guide]]

-----

## Still todo
1. Replace Arduino pro mini.
1. Re-mount ADXL345 on board.
1. Spin motor on new controller. [Self-learn](http://www.etotheipiplusone.net/?p=2373)
1. BMS wiring.
1. Shorten motor power cord.
1. Wire 3-position power-select to switch.
1. Drill/mount power switch hole.
1. Trace/cut surface metal shape.
1. Cut grip tape.
1. Mount grip tape.

### Decoration
1. Drill/wire/mount LED strips.
1. Wire 36v to 12v step-down.

### Bonus
1. Drill/wire/mount power adjust switch.
1. Drill/wire/mount voltage power meter.

## Trouble Shooting
* Always use a multi-meter to confirm no shorts between VCC and ground anywhere.
* Confirm the micro-controller pin you intend is connected to the sensor pin intended.
* Sanity test your motor by connecting the two "self-learn" wires, motor will spin if connected correctly; wires include: power, e-lock, and hall sensors.
* Each manufacturer's controller will respond to a different voltage range, adjust.