# Installation and configuration of the BL Touch sensor

## What we need

- [BL Touch Sensor](https://s.click.aliexpress.com/e/_9x0HI6) (if possible an original and not a China clone, as these work significantly worse and can show extreme deviations over time, so that the bed or the mesh hangs "crooked" afterwards)

- 1x [100 cm servo cable extension](https://s.click.aliexpress.com/e/_A3X8ci)

- 1x [50 cm servo cable extension](https://s.click.aliexpress.com/e/_A3X8ci)

- [Soldering iron](https://s.click.aliexpress.com/e/_9hpVjk) (please don't get the cheapest one)

- [Soldering wire with flux core](https://s.click.aliexpress.com/e/_Aoi7sI)

- PC with USB + Pronterface

- Some time

- Optional: [2x new Fans](https://s.click.aliexpress.com/e/_AYCmFg)


## Installation of the sensor

### Mount Bracket

First you need a bracket for the sensor. It doesn't really matter where it is attached, it should just be as close as possible and as far away as necessary from the nozzle. I decided to fit it directly into the original hotend housing and used this bracket for this purpose:

https://www.thingiverse.com/thing:5030218

The offset of the sensor is X=**-2** Y=**-25** and Z=**0**. These values ​​are already set as a standard. For other BLTouch mounts like the X-Carriage the values ​​would be e.g. X=29 Y=-15 and Z=0. However, all of this can be adjusted later via GCODE.


### Wiring for MEGA M/S/X

The wiring is comparatively simple, since the i3 Mega (M/S/X) already has an unused sensor pin. Since ground can also be tapped, you only need two soldering points on the small hotend board. Here you can simply solder the supplied 2-pin header.

The following diagram comes *not* from me, but from a user in some forum. unfortunately I don't know who the author is and I just hope that I can use the diagram like that. (To the author of the diagram : If that's not okay, please contact me)

![BLTouch wiring](https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/bltouch_wiring.jpg)


### Alternative wiring

The user [will-stevenson](https://github.com/will-stevenson) drew my attention to the fact that you can use the G1-G2-G3 pins instead of the 2-pin header if you have H3 and H4 bridges (see: https://github.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/issues/12). This gives you a cleaner solution that doesn't look so tinkered. To do this, you have to swap the 2-pin connector on the BLTouch sensor for a 3-pin.

![BLTouch wiring](https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/bltouch_wiring_alt.jpg)

### MEGA Pro wiring

The user [Stefan Kalscheuer](https://github.com/stklcode) draws my attention in [this ticket](https://github.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/issues/210) to the fact that the wiring of the MEGA Pro is different and he has documented two solutions to elegantly connect the BL Touch Sensor to the MEGA Pro. The free "X-Stop" connection can be used if you either change the two lines **A5** and **B5** in the upper green connector, or change the `Z_MIN_PROBE_PIN` (2) to the` X_STOP_PIN` (3) in the source code.

![BLTouch wiring](https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/bltouch_wiring_alt2.jpg)


One of the servo extensions is led out past the top of the board. So that nothing gets stuck. There is enough space in front of the connector for the cable. The circuit board can then be screwed tight:

[[https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/bltouch_02.jpg | width = 800px]]



The long cables can either be shortened or tamed with a cable tie ;)

[[https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/bltouch_03.jpg | width = 800px]]



And this is what it should look like when you have installed the board with the new pin header:

[[https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/bltouch_01.jpg | width = 800px]]



When routing the cables to the hotend you have to be careful not to tear off the heating cartridge:

[[https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/bltouch_04.jpg | width = 800px]]



When the sensor is properly seated, the retracted tip should look like this. When extended, it must protrude further than the nozzle.

[[https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/bltouch_06.jpg | width = 800px]]



And this is how it looks assembled. We simply put the servo cable into the black guide tube...

[[https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/bltouch_05.jpg | width = 800px]]



...where it comes out at the end:

[[https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/bltouch_07.jpg | width = 800px]]


The three wires of the BL Touch sensor control the servo, which can extend and retract the tip. These must be plugged correctly onto the pins of the Trigorilla mainboard. It is important to note which board you have (TRIGORILLA_14 v1.0 or v1.1), since the pin assignment has changed here. So please don't just plug it in and hope, but check very carefully whether the pins are correct and you have selected the right board.


The second servo extension is laid into the printer and connects the first extension to the mainboard. You can pull it directly between the sockets on the Anycubic Hub board without change:

[[https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/bltouch_08.jpg | width = 800px]]

And then put it up under the mainboard to the servo port:

[[https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/bltouch_09.jpg | width = 800px]]


In order to properly connect the BLTouch to the Trigorilla Board, + 5V and –GND must be swapped in most cases so that the assignment on the board is correct. The plug must not simply be plugged in. The pins must first be removed from the connector and then reinserted in the order described above. + 5V is down, ground / GND in the middle and the servo pin up.

As the user [Denise](https://github.com/didadum) informed me, there are from [Creality](https://www.creality3dshop.eu/collections/accessories/products/creality3d-bl-touch-auto-bed-leveling-sensor-for-cr-10-cr-10mini-ender-3-ender-5) a sensor that can also be installed and which already has the correct pin assignment. So please be careful when installing that you don't accidentally mix up + and - !

[[ https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/bltouch_switch_cable.jpg | width = 800px ]]

[[https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/bltouch_10.jpg | width = 800px]]

### Test 1

If you now switch on the printer, the tip of the sensor should move in and out a few times every second. If it doesn't, there is something wrong with the servo connection.



## Install the firmware

The installation can be done as usual via Cura. If you're not sure which board you have, try the 1.0 (_10 mark) first from here: https://github.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/#download

### Test 2

Start the BLTouch leveling via the special menu. After moving to Home, the nozzle lifts up and moves to the first point at X40 Y40 and should then extend the tip of the sensor. If that doesn't happen **IMMEDIATELY** switch off the printer and try the firmware with the **_11** mark. If it still doesn't work, the wiring is incorrect.

## Configuration

For the next steps we need the printer, a PC and Pronterface

1. Heat up the bed
2. **G28**
3. **G90**
4. **G1 Z10**
5. **G1 X40 Y40 F4000**
6. **M280 P0 S10**
7. **G91**
8. Slowly lower the nozzle with **G1 Z-1** or **G1 Z-0.1** or **G1 Z-0.02** until the sensor is triggered. NOT FURTHER!
9. If the sensor has triggered and flashes: **M280 P0 S160**
10. **M114** = Current position of the nozzle -> note! (e.g. Recv: X:40.00 Y:40.00 Z:1.30 E:0.00 Count X:3200 Y:3200 Z:520)
11. **G90**
12. **G1 X38 Y15 F4000** (values ​​from point 10 **+** offset of the sensor, i.e. X=40+(-2) and Y=40+(-25))
13. **G91**
14. Place a sheet of paper under the nozzle
15. Slowly lower the nozzle with **G1 Z-1** or **G1 Z-0.1** or **G1 Z-0.02** until the paper is difficult to move.
16. **M114** = Current position of the nozzle -> note! (e.g. Recv: X:38.00 Y:15.00 Z:0.70 E:0.00 Count X:3200 Y:3200 Z:520)
17. Subtract the Z value from point 16 from that from point 10 -> 1.30 - 0.7 = **0.6 mm** -> This is our Z offset.
18. **M851 Z-0.6**
19. **M500**
20. Carry out BL Touch leveling again via the display. Finished.

From now on you never have to change anything again. Autoleveling can be carried out at any time. After the successful run, the created mesh is automatically saved.

## Application

In order to load and "observe" the mesh leveling before printing, the following must be added in the start code after the G28:
**M420 S1**

That's it

Here is the auto-leveling in action:

[![BLTouch on Youtube](https://img.youtube.com/vi/CsGuqukLUg4/0.jpg)](https://www.youtube.com/watch?v=CsGuqukLUg4)

## Troubleshooting

If everything appears correct and the automatic leveling starts, but stops at the second measuring point and the error message "Probing Failed" appears in Pronterface, this is an indication that the Z-offset was not set correctly and the sensor suddenly reaches a point which is below the height of the nozzle.

## Addendum

If your sensor is in a different place, you can change not only the Z, but also the X and Y offset with the Gcode **M851**. (See: https://marlinfw.org/docs/gcode/M851.html )

In addition, my version of the installation is only one of many. If you're using the servo port for something else, you can also use an adjacent pin. Of course, it has to be adjusted in the firmware. My precompiled firmware versions always refer to the pin assignment I suggested.