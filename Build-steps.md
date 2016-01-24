#### Fabrication
1. Cut two box tube sections.
1. Cut to length and drill bolt holes in side rails.
1. Drill axle hole in side rail. Lock washer recommended.
1. Assemble tubes, rail and motor. Spacers may be necessary for motor/tube width.
1. Measure and cut deck hole for motor. Balance over centering.
1. Drill/tap deck mount holes into tube.
1. Drill deck holes and mount.
1. Drill/mount charge input hole.
1. Wire charger input to BMS card (series charging only).

### Electronics
1. Solder/wire Arduino on proto-board.
1. Solder/wire ADXL345 on proto-board.
1. Solder/wire DAC on proto-board.
1. Solder/wire relay proto-board.
1. Upload Arduino firmware via USB. First test +/- pins to avoid shorting components.
1. Wire 36v to 12v power adapter and split from main motor power.
1. Connect motor: 3 phase wires, 5 hall sensor wires, 2 throttle wires, reverse relay.
1. Wire batteries to BMS card (series charging only).
1. Wire BMS to charger, and motor/arduino (series charging only).

-----

## Still todo
1. Mount ADXL345 on board.
1. Spin motor on new controller. Probably an e-lock.
1. BMS wiring.
1. Shorten motor power cord.
1. Wire 3-position power-select to switch.
1. Drill/mount power switch hole.
1. Create surface shape.
1. Cut surface cover.
1. Cut grip tape.
1. Mount grip tape.

### Decoration
1. Drill LED wire hole.
1. Mount [waterproof 12v RGB LED strips](http://www.amazon.com/gp/product/B00MGMUG72?psc=1&redirect=true&ref_=oh_aui_detailpage_o00_s00).
1. Wire LEDs to board, using [N-channel MOSFETs](http://www.amazon.com/gp/product/B01278UY9O?psc=1&redirect=true&ref_=oh_aui_detailpage_o01_s00) and resisters.
1. Wire [36v to 12v step-down](https://www.google.com/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=36+to+12V+Buck+Step+Down+Power+Supply+Voltage+Regulators&tbm=shop).

### Bonus
1. Drill/mount power adjust switch hole.
1. Wire power adjust switch, [3-position waterproof wwitch](http://www.amazon.com/gp/product/B00XBFWDV0?psc=1&redirect=true&ref_=oh_aui_detailpage_o03_s00), to 3-pin motor adjust.
1. Drill/wire/mount voltage power meter.