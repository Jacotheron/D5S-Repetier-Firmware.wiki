These are a set of basic settings you might want to change, or at least see the value of.

The format is first the name of the setting (which you can easily search for) and then the value from my firmware, and in brackets the line number you can find it on.

## Steps Per MM
The printer needs to know how many steps the printer have for 1mm of movement so that it can convert a distance, from the gcode file, into a number of steps. The values used here are correct for a D5S machine. The E-steps may be updated based on your own findings.

    XAXIS_STEPS_PER_MM 80 (66)
    YAXIS_STEPS_PER_MM 80 (67)
    ZAXIS_STEPS_PER_MM 320 (68)
    EXT0_STEPS_PER_MM 310 (82)

## Decoupling settings
The reason for decoupling settings are simple: to detect if the temperature sensor is no longer thermally connected to the heater - since this will result in an uncontrollable heater.

#### DECOUPLING_TEST_MAX_HOLD_VARIANCE 20 (72)
The firmware checks if the heater and sensor got decoupled, which is dangerous. Since it will never reach target
temperature, the heater will stay on for every which can burn your printer or house.
As an additional barrier to your smoke detectors (I hope you have one above your printer) we now
do some more checks to detect if something got wrong.

If the temp. is on hold target, it may not sway more then this degrees celsius, or we mark
sensor as defect.

#### DECOUPLING_TEST_MIN_TEMP_RISE 1 (73)
Minimum temp. rise we expect after the set duration of full heating is over.
Always keep a good safety margin to get no false positives. If your period is e.g. 10 seconds
because at startup you already need 7 seconds until heater starts to rise temp. for sensor
then you have 3 seconds of increased heating to reach 1°C.

#### KILL_IF_SENSOR_DEFECT 1 (74)
Set to 1 if you want firmware to kill print on decouple, or set to 0 to not kill the print (dangerous).

#### EXT0_DECOUPLE_TEST_PERIOD 20000 (116)
Time in ms between a heater action and test of success. Must be more then time between turning heater on and first temp. rise! 

0 will disable decoupling test

## Extruder Settings

#### EXT0_TEMPSENSOR_TYPE 1 (83)
What type of sensor is used? Ones in bold are recommended.
* 0 is no thermistor/temperature control
* **1 is 100k thermistor (Epcos B57560G0107F000 - RepRap-Fab.org and many other)**
* 2 is 200k thermistor
* 3 is mendel-parts thermistor (EPCOS G550)
* 4 is 10k thermistor
* 8 is ATC Semitec 104GT-2
* 12 is 100k RS thermistor 198-961
* 13 is PT100 for E3D/Ultimaker
* 14 is 100K NTC 3950
* 5 is userdefined thermistor table 0
* 6 is userdefined thermistor table 1
* 7 is userdefined thermistor table 2
* 50 is userdefined thermistor table 0 for PTC thermistors
* 51 is userdefined thermistor table 0 for PTC thermistors
* 52 is userdefined thermistor table 0 for PTC thermistors
* 60 is AD8494, AD8495, AD8496 or AD8497 (5mV/degC and 1/4 the price of AD595 but only MSOT_08 package)
* 61 is AD8494, AD8495, AD8496 or AD8497 (5mV/degC and 1.25 Vref offset like adafruit breakout)
* 97 Generic thermistor table 1
* 98 Generic thermistor table 2
* 99 Generic thermistor table 3
* **100 is AD595 *Thermocouple Amplifier for D5S**
* 101 is MAX6675
* 102 is MAX31855

#### EXT0_MAX_FEEDRATE 50
// The following speed settings are for skeinforge 40+ where e is the
// length of filament pulled inside the heater. For repsnap or older
// skeinforge use higher values.
//  Overridden if EEPROM activated.