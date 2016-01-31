Charts to come.

* Arduino: RAW to Power: 5v
* Arduino: GND to Power: GND
* Arduino: A4 to ADXL345: SDA
* Arduino: A5 to ADXL345: SCL
* Arduino: VCC to ADXL345: VCC
* Arduino: GND to ADXL345: GND
* Arduino: VCC to DAC: VCC (via reverse protection diode)
* Arduino: GND to DAC: GND
* Arduino: 6 to Relay: CH1
* Arduino: GND to Relay: DC+
* Arduino: GND to Relay: DC-
* ADXL345: SDA to DAC: SDA
* ADXL345: SCL to DAC: SCL
* DAC: GND to Throttle: GND
* DAC: OUT to Controller throttle: Signal wire - Yellow/White
* DAC: GND to Controller throttle: GND - Black

---

* Controller: Phase - Blue (large) to Motor: Phase - Blue (large)
* Controller: Phase - Green (large) to Motor: Phase - Green (large)
* Controller: Phase - Yellow (large) to Motor: Phase - Yellow (large)
* Controller: Hall - Blue (tiny) to Motor: Hall - Blue (tiny)
* Controller: Hall - Green (tiny) to Motor: Hall - Green (tiny)
* Controller: Hall - Yellow (tiny) to Motor: Hall - Yellow (tiny)
* Controller: Hall - Red (tiny) to Motor: Hall - Red (tiny)
* Controller: Hall - Black (tiny) to Motor: Hall - Black (tiny)

---

@todo

* Battery: 36v+ to Controller: Power - Red (large)
* Battery: GND to BMS: B-
* BMS: P- to Controller: Power - Black (large)
* BMS: ??? to Charger: Power 36v
* BMS: ??? to Charger: GND