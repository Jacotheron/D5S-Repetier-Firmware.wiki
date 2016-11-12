To enable a Heatbed control from the firmware, you will need the following:
* An older style mainboard - you want one that looks like this ![Older D5S Mainboard](http://cdn.shopify.com/s/files/1/0299/7809/files/D5S_Power_Lock_Pic_2.jpg)
    * if yours look like the photos in [This Post](https://groups.google.com/d/msg/wanhao-printer-3d/owyVKeBGOFk/OV8DJL-XAgAJ), you are out of luck - it is not compatible.
* A Power Expander - you can get one from [RepRap.me](http://www.reprap.me/power-expander.html)
* A heatbed of your choice, I recommend a 300x200 also from RepRap.me - same as what I am using.
* A separate Power Supply, with enough power to run your heatbed. Heatbeds draw a lot of power, I recommend a 24V Power Supply (will give you the greatest amount of power for not too much current).
* A temperature sensor on the heatbed, recommended a thermistor (requires a voltage divider for signal to board).

The article assumes your heatbed is mostly connected and setup (with thick wires for a lot of power etc).

Installing the heatbed (references based on the image above):
1. The top center of the board, have 3 temperature sensor inputs, TEMP0 is already used by the extruder, you need to use the TEMP1 for the temperature sensor (see the Voltage Divider options to get a correct signal).
2. The right side of the board have 3 high power outputs, one is already used by the extruder, you want to use the center one:
    1. Find out which side is positive and which is negative on the output (since the Power Expander needs to know), by following the traces (one going through the Mosfet - that large component standing up - is the negative).
    2. Connect wires between the Power Output and the Power Expander's Signal with the correct polarity.
3. Connect your Power Supply to the Power Expander's Power In, and your heatbed to the Power Expander's Power Out.

If your firmware is correctly setup, it will now be able to read the temperature and control the heatbed's temperature.

## Firmware setup:
* HAVE_HEATED_BED 0
    * Set to 1 to enable the heatbed (it will show just below the extruder on the display).
* HEATED_BED_MAX_TEMP 120
* SKIP_M190_IF_WITHIN 3
    * Do not wait if target is within this much degrees of the actual.
* HEATED_BED_SENSOR_TYPE 1
    * Same sensor types allowed as for the extruder.
* HEATED_BED_HEAT_MANAGER 0
    * How to control the heatbed temperature. 0 is easiest.
* HEATED_BED_DECOUPLE_TEST_PERIOD 300000
* UI_SET_PRESET_HEATED_BED_TEMP_PLA 60
* UI_SET_PRESET_HEATED_BED_TEMP_ABS 110
* UI_SET_MIN_HEATED_BED_TEMP  30
* UI_SET_MAX_HEATED_BED_TEMP 120

## FAQs
### Why use a separate Power Supply?
The D5 is using 19V to power itself. 19V is not a standard in the industry, and getting a 19V heatbed just does not exist. While you can use a 12V heatbed, your energy draw (Watts) will be double that of the 12V. Using a 24V heatbed and giving it only 19V and you might not reach temperatures high enough.

The Power supply is also only able to give 19V @ 6A (120W max). To power a heatbed this size, you need 150W dedicated as a minimum (mine draws about 180W alone), there is simply no way the D5S power supply can sustain a heatbed.

### Why use a Power Expander?
The Power Expander is a very simple board with a giant mosfet on it to control the power output. In addition to this mosfet, it have an optocoupler component which isolates the input signal from the input power - this makes it safe to control something powered by another power supply.

The Mosfet have the added benefits that there are no moving parts like in a relay (that can potentially burn when switching up to 30A on/off), and there is no 'tick/tock' sounds when it switches on and off. A Mosfet is also able to handle PWM signals (required for PID tuning), where it switches on and off thousands of time per second (a relay will burn up in only a few seconds).

## Ideas
You may have to print and create a box for the power supply, maybe make something removable from the printer if you need to move the printer regularly. I am using a 4-pin XLR connector to connect my power supply to the printer, and then the power supply (with Power Expander in same box) to the heatbed using silicone covered wires (heat resistant).