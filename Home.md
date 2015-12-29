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

### Components
* **Micro-controller** - pick your favorite tiny Arduino.
  * [Beetle](http://www.dfrobot.com/index.php?route=product/product&product_id=1075#.Vm41SWSDFBc)
  * [Trinket](https://www.adafruit.com/product/1501) - only 5.2K RAM, too small for current program
  * [Arduino Pro Mini](https://www.sparkfun.com/products/11113)
  * [Arduino Pro](https://www.sparkfun.com/products/10915)
* **Accelerometer** - triple axis, ADXL345.
  * [dfRobot](http://www.dfrobot.com/index.php?route=product/product&filter_name=SEN0032&product_id=383#.Vm400WSDFBc)
  * [Adafruit](https://www.adafruit.com/products/1231)
* **Hub controller** - buy one with the motor.
  * Best results when bought with motor for wiring match.
  * Be SURE to get reverse capable!
  * Options:
    * [raw board for experts](http://www.ebay.com/itm/12V-36V-500W-Brushless-Motor-Controller-Hall-Motor-Balanced-Car-Driver-Board-/271747660399?hash=item3f456c3a6f:g:AHkAAOSw-W5UvnVE)
    * [scooter controller](http://tncscooters.com/index.php?route=product/product&product_id=181)
    * [nice 36v selection - get reverse](http://www.electricscooterparts.com/speedcontrollers36volt.html) - little expensive
    * [alibaba search](http://www.alibaba.com/trade/search?fsb=y&IndexArea=product_en&CatId=&SearchText=36v+brushless+controller+reverse)
    * [eBay search](http://www.ebay.com/sch/i.html?_from=R40&_trksid=p2050601.m570.l1313.TR0.TRC0.H0.X36v+brushless+controller+reverse.TRS0&_nkw=36v+brushless+controller+reverse&_sacat=0)
* **Hub motor wheel** - 300-500 watts, 36/48v, gearless, 6-9" hub size.
  * [Lunyee 9"](http://www.lunyee.com/News_Show.php?theId=201) - beastly
  * [Lunyee 8"](http://www.lunyee.com/News_Show.php?theId=193) - lite outdoors
  * [Lunyee 6"](http://lunyee.en.alibaba.com/product/60364201172-220483551/6_24v_250w_DC_brushless_electric_scooter_motor.html) - city
* **Relay** - small switch, for reverse.
  * [Tutorial](https://developer.mbed.org/users/4180_1/notebook/ssr-breakout-boards/)
  * [1 channel 5V solid state relay search](https://www.google.com/search?q=1+Channel+dc+5V+Solid+State+Relay&oq=1+Channel+dc+5V+Solid+State+Relay&aqs=chrome..69i57j69i64j69i60.341j0j9&sourceid=chrome&es_sm=91&ie=UTF-8#q=1+Channel+dc+5V+Solid+State+Relay&tbm=shop)
* **Batteries** - 3 x (3S x 4v) LiPo cells recommended.
  * [Zippy 4Ah](http://www.hobbyking.com/hobbyking/store/__72362__ZIPPY_Compact_4000mAh_3s_40c_Lipo_Pack_US_Warehouse_.html)
  * [Multistar 5.2Ah](http://www.hobbyking.com/hobbyking/store/uh_viewItem_B.asp?idProduct=64433)
* **Series connector** - make setup easy.
  * [XT90 10AWG](https://www.hobbyking.com/hobbyking/store/uh_viewItem.asp?idProduct=51099)
* **Series charging** - fast, on-board, be careful.
  * [Tutorial](http://neptronix.org/posts/lipotutorial.html)
  * [9S BMS card](http://www.ebay.com/itm/like/221809130907?ul_noapp=true&chn=ps&lpid=82)
  * [9S BMS card](http://bestechpower.com/333v9spcmbmspcbforli-ionli-polymerbatterypack/PCM-D124.html)
  * [10S BMS card](http://www.banggood.com/10-String-36V-Li-ion-Cell-40A-w-Balance-Battery-Protection-Module-Board-p-984595.html)
  * [10S BMS card](http://www.batterysupports.com/36v-37v-42v-10s-30a-10x-36v-lithium-ion-lipolymer-battery-bms-p-265.html)
* **Parallel charging** - safer, slow, annoying.
  * [Tutorial video](https://www.youtube.com/watch?v=7wj-EB4-71M)
  * [2-6S parallel board](http://www.hobbyking.com/hobbyking/store/__14856__HobbyKing_Parallel_charging_Board_for_6_packs_2_6S_XT_60_.html)
  * [3x3S 11.1V splitter](http://www.banggood.com/DYX-0010-11_1V-3S-Battery-Charging-Charge-Cable-3-In-1-For-QAV250-GE260-p-979384.html)
* **Charger** - depending on parallel/series choice.
  * [36v lipo charger search](https://www.google.com/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#tbm=shop&q=charger+36V+lipo)
  * [3S lipo charger search](https://www.google.com/webhp?sourceid=chrome-instant&ion=1&espv=2&ie=UTF-8#q=3S+lipo+charger&tbm=shop)
* **Voltage step-down** - just one power source.
  * [DC-DC 12V-48V to 5V 1A/5W](http://www.amazon.com/Puuli-Converter-Voltage-Regulator-Waterproof/dp/B0185ES22A/ref=wl_mb_wl_huc_clickstream_2_dp)
  * [USB output](http://www.amazon.com/Converter-Volatge-Regulator-Transformer-Displayer/dp/B016XI9CZQ/ref=sr_1_1)
* **Skateboard** - room for style, get grip tape.
* **Metal frame** - angle rails with cover, or one rectangular tube.
  * [Angle Aluminum](http://www.onlinemetals.com/merchant.cfm?id=63&step=2&top_cat=60)
  * [Rectangular tube](https://www.onlinemetals.com/merchant.cfm?id=1269&step=2&top_cat=60)

**Approx price:** $375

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