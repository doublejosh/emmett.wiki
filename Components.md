Finding the parts is at least 1/3 of the battle. **Approx price:** $400

|-Part-|-Price-|
|-----|-----|
|- Hub motor wheel -|- $150 -|
|- Hub controller -|- $40 -|
|- Batteries -|- $100 -|
|- BMS card -|- $20 -|
|- Charger -|- $35 -|
|- Skate deck -|- $20 -|
|- Micro-controller -|- $10 -|
|- Frame -|- $50 -|
|- Accelerometer -|- $10 -|
|- Digital to Analog -|- $5 -|
|- Voltage step-down -|- $10 -|
|- Latch button -|- $10 -|


## Motor / Power / Body

#### Hub motor wheel
A wheel with an internal brushless motor keeps it elegant. Brushless motors last much longer; it also needs to be "gearless" AKA "direct drive." An 8-11" wheel size is recommended for a standard skateboard.
  * [Lunyee 9"](http://www.lunyee.com/News_Show.php?theId=201) - 36/48v 350/500w
  * [Lunyee 8"](http://www.lunyee.com/News_Show.php?theId=193) - 36v 350w

#### Hub controller
Brushless motors require phased power, monitored by Hall sensors. Commodity controllers will accomplish this for you. ~~Be sure to get reverse capable.~~ Accomplish reverse via relays on the phase power. STILL EXPERIMENTING
  * [raw board for experts](http://www.ebay.com/itm/12V-36V-500W-Brushless-Motor-Controller-Hall-Motor-Balanced-Car-Driver-Board-/271747660399?hash=item3f456c3a6f:g:AHkAAOSw-W5UvnVE)
  * [scooter controller](http://tncscooters.com/index.php?route=product/product&product_id=181)
  * [nice 36v selection - get reverse](http://www.electricscooterparts.com/speedcontrollers36volt.html) - little expensive
  * [alibaba search](http://www.alibaba.com/trade/search?fsb=y&IndexArea=product_en&CatId=&SearchText=36v+brushless+controller+reverse)
  * [eBay search](http://www.ebay.com/sch/i.html?_from=R40&_trksid=p2050601.m570.l1313.TR0.TRC0.H0.X36v+brushless+controller+reverse.TRS0&_nkw=36v+brushless+controller+reverse&_sacat=0)

#### Batteries
Limited space means grouping several LiPo (lithium polymer) batteries; 3 x 3S (three cell) for 36v is recommended. Charging LiPo is more delicate/dangerous than old lead acid, but it's lighter and smaller, etc... worth it.
  * [Zippy 4Ah](http://www.hobbyking.com/hobbyking/store/__72362__ZIPPY_Compact_4000mAh_3s_40c_Lipo_Pack_US_Warehouse_.html)
  * [Multistar 5.2Ah](http://www.hobbyking.com/hobbyking/store/uh_viewItem_B.asp?idProduct=64433)

**Series connector**

Simplify with these adapters (optional, just solder).
  * [XT60 harness](http://www.hobbyking.com/hobbyking/store/__36974__XT60_Harness_for_2_Packs_in_Series_1pc_US_Warehouse_.html)

#### Battery management
LiPo charging, while in series, requires ensuring cells are getting power evenly... and NOT overcharging (will result in a chemical fire, seriously). Worth the hassle for fast, on-board charging, just be careful. Carefully monitor the voltage the first few times you charge to ensure limits are working. Charging in series without a BMS will work.. but you'll be stuck checking the voltage level every 15 minutes. You can push the charge up to 39v for a 36v setup.
  * [Tutorial](http://neptronix.org/posts/lipotutorial.html)
  * [9S BMS card](http://www.bestechpower.com/333v9spcmbmspcbforli-ionli-polymerbatterypack/PCM-D205.html)
  * [9S BMS card](http://www.ebay.com/itm/like/221809130907?ul_noapp=true&chn=ps&lpid=82)
  * [9S BMS card](http://bestechpower.com/333v9spcmbmspcbforli-ionli-polymerbatterypack/PCM-D124.html)
  * [10S BMS card](http://www.banggood.com/10-String-36V-Li-ion-Cell-40A-w-Balance-Battery-Protection-Module-Board-p-984595.html)
  * [10S BMS card](http://www.batterysupports.com/36v-37v-42v-10s-30a-10x-36v-lithium-ion-lipolymer-battery-bms-p-265.html)

**Parallel charging**

If these batteries freak you out, the safer, slow (and annoying) option is to pull them out and charge in parallel.
  * [Tutorial video](https://www.youtube.com/watch?v=7wj-EB4-71M)
  * [2-6S parallel board](http://www.hobbyking.com/hobbyking/store/__14856__HobbyKing_Parallel_charging_Board_for_6_packs_2_6S_XT_60_.html)
  * [3x3S 11.1V splitter](http://www.banggood.com/DYX-0010-11_1V-3S-Battery-Charging-Charge-Cable-3-In-1-For-QAV250-GE260-p-979384.html)

#### Charger
You'll need either: 36v charger for series with BMS, or one capable of doing 3S (usually adjustable) with batteries in parallel.
  * [36v lipo charger search](https://www.google.com/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#tbm=shop&q=charger+36V+lipo)
  * [3S lipo charger search](https://www.google.com/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=3S+lipo+charger&tbm=shop)

#### Skateboard
Room for style, but recommended to get an oversize width for room. Also get grip tape.

#### Metal frame
Easiest option is one rectangular tube; minimum 2"x5" 1/8" thickness. Alternately you could use 90 degree angle rails with a cover, but it requires more construction.
  * [Angle Aluminum](http://www.onlinemetals.com/merchant.cfm?id=63&step=2&top_cat=60)
  * [Rectangular tube](https://www.onlinemetals.com/merchant.cfm?id=1269&step=2&top_cat=60)

#### Latching Button
Of course you need an on/off button, time for style (like an LED ring), must be rated for 36v. Careful to avoid a momentary switch.
  * [LED ring](http://www.amazon.com/gp/product/B019WRH3OC?psc=1&redirect=true&ref_=oh_aui_detailpage_o01_s00) note: low power need
  * [White LED ring](http://www.amazon.com/Langir-1no1nc-Latching-Illuminated-Button/dp/B00Y9IZS9W/ref=sr_1_4?s=industrial&ie=UTF8&qid=1452762705&sr=1-4&keywords=Latching+Button+Switch+36V+waterproof+-momentary) note: low power need
  * [Plastic push](http://www.amazon.com/Locking-Waterproof-Plastic-Pushbutton-Switch/dp/B00VFY5BV8/ref=sr_1_2?s=industrial&ie=UTF8&qid=1452762705&sr=1-2&keywords=Latching+Button+Switch+36V+waterproof+-momentary)

## Electronics

#### Micro-controller
Pick your favorite tiny Arduino.
  * [Beetle](http://www.dfrobot.com/index.php?route=product/product&product_id=1075#.Vm41SWSDFBc)
  * [Trinket](https://www.adafruit.com/product/1501) - only 5.2K RAM, too small for current program
  * [Arduino Pro Mini](https://www.sparkfun.com/products/11113) - [more info](https://www.arduino.cc/en/Main/ArduinoBoardProMini)
  * [Arduino Pro](https://www.sparkfun.com/products/10915)

**USB Communication**

Mini Arduinos often only have pins and require a breakout to connect to a laptop via USB.

 * [FTDI Breakout 5V](https://www.google.com/webhp?ion=1&espv=2&ie=UTF-8#q=FTDI+Breakout+5V&tbm=shop) - upload firmware

#### Accelerometer
Accomplish sensing tilt angles with just one triple axis ADXL345 accelerometer. These speak both SPI and i2c.
  * [dfRobot](http://www.dfrobot.com/index.php?route=product/product&filter_name=SEN0032&product_id=383#.Vm400WSDFBc)
  * [Adafruit](https://www.adafruit.com/products/1231)

#### Digital to Analog
Controlling the throttle purely via PWM can produce jumpy results, which can be smoothed with a MCP4725 DAC (digital to analog converter. This sensor speaks i2c.
  * [Adafruit](https://www.adafruit.com/products/935)
  * [SparkFun](https://www.sparkfun.com/products/12918)
  * [hookup diagram](http://www.drotek.fr/photos/drotek%20-%20MPU6050-%20arduino%20I2C.jpg)

#### Relay -- IN PROGRESS
Switch for reverse.
  * [Tutorial](https://developer.mbed.org/users/4180_1/notebook/ssr-breakout-boards/)
  * [1 channel 5V solid state relay search](https://www.google.com/search?q=1+Channel+dc+5V+Solid+State+Relay&oq=1+Channel+dc+5V+Solid+State+Relay&aqs=chrome..69i57j69i64j69i60.341j0j9&sourceid=chrome&es_sm=91&ie=UTF-8#q=1+Channel+dc+5V+Solid+State+Relay&tbm=shop)

**Prototype board**

Best to have a central board to attach all components.

**Voltage step-down/regulator**

Optionally, you can use a voltage step-down to power the electronics... or you just use an extra 5v out from the motor controller (recommended). The step-down will also need a diode to protect against surge backs.
  * ~~[DC-DC 12V-48V to 5V 1A/5W](http://www.amazon.com/Puuli-Converter-Voltage-Regulator-Waterproof/dp/B0185ES22A/ref=wl_mb_wl_huc_clickstream_2_dp)~~ use an extra 5v +/- from controller
  * [Buck Converter 8-45V to 5V 3A](http://www.amazon.com/gp/product/B01239CWII?psc=1&redirect=true&ref_=oh_aui_detailpage_o09_s00)
  * [USB output](http://www.amazon.com/Converter-Volatge-Regulator-Transformer-Displayer/dp/B016XI9CZQ/ref=sr_1_1) - [another](http://www.ebay.com/itm/like/271961730371?ul_noapp=true&chn=ps&lpid=82)

## Decoration
* [Waterproof 12v RGB LED strip](http://www.amazon.com/gp/product/B00MGMUG72?psc=1&redirect=true&ref_=oh_aui_detailpage_o00_s00)
* [N-channel MOSFETs](http://www.amazon.com/gp/product/B01278UY9O?psc=1&redirect=true&ref_=oh_aui_detailpage_o01_s00) and resisters for LEDs
* [36v to 12v step-down](https://www.google.com/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=36+to+12V+Buck+Step+Down+Power+Supply+Voltage+Regulators&tbm=shop)

## Bonus
* [3-position power adjustment waterproof switch](http://www.amazon.com/gp/product/B00XBFWDV0?psc=1&redirect=true&ref_=oh_aui_detailpage_o03_s00)
* Voltage meter
  * [percentage, hours, round](http://www.amazon.com/gp/product/B001E3N6A8?keywords=Voltmeter%20LED%2036v&qid=1453598519&ref_=sr_1_72&sr=8-72)
  * [percentage, round](http://www.amazon.com/gp/product/B00NTT0716?keywords=Voltmeter%20LED%2036v&qid=1453598475&ref_=sr_1_28&sr=8-28), [another](http://www.ebay.com/itm/12-24-36-48-72V-Volt-Car-Battery-Charge-Status-Meter-Indicator-Gauge-LED-HQ-4NB3-/281791235602?hash=item419c110612:g:ZV8AAOSwDNdV6XaY)