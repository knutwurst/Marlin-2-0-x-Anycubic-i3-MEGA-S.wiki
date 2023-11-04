# Installation und Konfiguration des BL Touch Sensors

## Was wir benötigen

- [BL Touch Sensor](https://s.click.aliexpress.com/e/_9x0HI6) (nach Möglichkeit ein originaler und kein China-Clone, da diese deutlich schlechter arbeiten und über die Zeit extreme Abweichungen aufweisen können, so dass das Bett bzw das Mesh hinterher "schief" hängt)

- 1x [100cm Servo-Verlängerung](https://s.click.aliexpress.com/e/_A3X8ci)

- 1x [50cm Servo-Verlängerung](https://s.click.aliexpress.com/e/_A3X8ci)

- [Lötkolben](https://s.click.aliexpress.com/e/_9hpVjk) (kauft euch nichts billiges bitte.)

- [Lötzinn mit Flussmittel-Kern](https://s.click.aliexpress.com/e/_Aoi7sI)

- PC mit USB + Pronterface

- Etwas Zeit

- Optional: [2x neue Lüfter](https://s.click.aliexpress.com/e/_AYCmFg)

(Die obigen Links sind affiliate-Links zu Aliexpress. Ihr könnt natürlich auch woanders kaufen. Mir ist das nicht wichtig. Aber ihr zahlt ja nicht drauf, wenn ihr die Links benutzt und unterstützt damit dieses Projekt etwas. Danke :) )

## Einbau des Sensors

### Halterung 

Zuerst benötigt man eine Halterung für den Sensor. Wo man ihn anbringt ist eigentlich egal, er sollte nur so dicht wie möglich und so weit weg wie nötig an der Düse sein. Ich habe mich dafür entschieden, ihn direkt in das originale Hotend-Gehäuse einzubauen und dafür diese Halterung verwendet:

https://www.thingiverse.com/thing:5030218

Hierbei beträgt der Offset des Sensors X=**-2** Y=**-25** und Z=**0**. Diese Werte sind als Standard schon gesetzt. Für andere Halterungen wie den X-Carriage wären die Werte z.B. X=29 Y=-15 und Z=0. All dies lässt sich aber im späteren Verlauf noch per GCODE anpassen.


### MEGA M/S/X Verdrahtung

Die Verdrahtung ist vergleichsweise einfach, da beim i3 Mega (M/S/X) schon ein unbelegter Sensor-Pin vorhanden ist. Da Masse auch abgreifbar ist, benötigt man nur zwei Lötpunkte auf der kleinen Hotend-Platine. Hier kann man die mitgelieferte 2-Pin-Stiftleiste einfach anlöten.

Nachfolgende Grafik kommt *nicht* von mir, sondern von einem User in irgendeinem Forum. leider weiß ich nicht wer der Autor ist und ich hoffe einfach, dass ich die Grafik so verwenden darf. (An den Autor der Grafik: Wenn das nicht okay, ist, dann melde dich bitte bei mir)

[[/images/bltouch_wiring.jpg]]

### Alternative Verdrahtung

Der User [will-stevenson](https://github.com/will-stevenson) hat mich darauf aufmerksam gemacht, dass man statt der 2-Pin Stiftleiste auch die G1-G2-G3 Pins verwenden kann, wenn man H3 und H4 brückt (Siehe: https://github.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/issues/12). Hierbei erhält man eine sauberere Lösung, die nicht so sehr gebastelt aussieht. Dafür muss man an dem BLTouch Sensor den 2-Pin Stecker gegen einen 3-Pin tauschen.

[[/images/bltouch_wiring_alt.jpg]]


### MEGA Pro Verdrahtung

Der User [Stefan Kalscheuer](https://github.com/stklcode) machte mich in [diesem Ticket](https://github.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/issues/210) darauf aufmerksam, dass die Verdrahtung beim MEGA Pro eine andere ist und hat dabei gleich zwei Lösungen dokumentiert um den BL Touch Sensor elegant am MEGA Pro anzuschließen. Hierbei kann der freie "X-Stop" Anschluss verwendet werden, wenn man entweder im oberen grünen Stecker die zwei Leitungen **A5** und **B5** wechselt, oder in der Firmware den `Z_MIN_PROBE_PIN` (2) gegen den `X_STOP_PIN` (3) tauscht.

[[/images/bltouch_wiring_alt2.jpg]]

Die eine Servo-Verlängerung führt man oben an der Platine vorbei nach außen. So dass nichts klemmt. Vor dem Stecker ist für das Kabel genug Platz. Die Platine kann man danach festschrauben:

[[ /images/bltouch_02.jpg | width = 800px ]]



Die langen Kabel kann man entweder kürzen oder mit einem Kabelbinder zähmen ;)

[[ /images/bltouch_03.jpg | width = 800px ]]



Und so sollte es ungefähr aussehen, wenn man die Platine mit der neuen Stiftleiste bestückt wieder eingebaut hat:

[[ /images/bltouch_01.jpg | width = 800px ]]



Bei der Kabelführung zum Hotend muss man ein wenig vorsichtig sein, um nicht die Heizpatrone abzureißen. Es passt aber alles:

[[ /images/bltouch_04.jpg | width = 800px ]]



Wenn der Sensor richtig sitzt, sollte die eingefahrene Spitze so aussehen. Ausgefahren muss sie tiefer ragen, als die Düse.

[[ /images/bltouch_06.jpg | width = 800px ]]



Und so sieht es zusammengebaut aus. Das Servokabel legen wir einfach mit in den schwarzen Führungsschlauch...

[[ /images/bltouch_05.jpg | width = 800px ]]



...wo es am Ende wieder herauskommt:

[[ /images/bltouch_07.jpg | width = 800px ]]


Die drei Adern des BL Touch Sensors steuern den Servo, welcher die Spitze ein- und ausfahren kann. Diese müssen korrekt auf die Pins des Trigorilla-Mainboards gesteckt werden. Wichtig ist hierbei zu beachten, welches Board man besitzt (TRIGORILLA_14 v1.0 oder v1.1), da sich hier die Pinbelegung geändert hat. Also bitte nicht einfach draufstecken und hoffen, sondern ganz exakt prüfen, ob die Pins stimmen und man das richtige Board ausgewählt hat.


Die zweite Servo-Verlängerung wird im Drucker verlegt und verbindet die erste Verlängerung mit dem Mainboard. Man kann es ohne Veränderung direkt zwischen den Buchsen auf der Anycubic Hub Platine vorbeiziehen:

[[ /images/bltouch_08.jpg | width = 800px ]]

Und dann nach oben unter dem Mainboard hindurch zu dem Servoport legen:

[[ /images/bltouch_09.jpg | width = 800px ]]



Es gibt unterschidliche varianten von Servo Verlängerungen. Am weitesten verbreitet sind Graupner/JR und Futaba:

**weiß / orange   = Signal**

**rot 		= +5V**

**schwarz / braun = Masse/Ground**


[[ /images/servo_graupner.jpg | width = 400px ]]
[[ /images/servo_futaba.jpg | width = 400px ]]

Um den BLTouch nun richtig am Trigorilla Board anzuschliesen muss +5V und –GND getauscht in den meisten Fällen getauscht werden, damit die Belegung am Board stimmt. Der Stecker darf nicht einfach aufgesteckt werden. Die Pins müssen erst aus dem Stecker herausgenommen und dann wieder in der oben beschriebenen Reihenfolge eingesteckt werden. +5V ist unten, Masse/GND in der Mitte und der Servo-Pin oben.

Wie mir der User bzw die Userin [Denise](https://github.com/didadum) mitgeteilt hat, gibt es von [Creality](https://www.creality3dshop.eu/collections/accessories/products/creality3d-bl-touch-auto-bed-leveling-sensor-for-cr-10-cr-10mini-ender-3-ender-5) einen Sensor, den man auch verbauen kann und welcher schon die korrekte Pinbelegung aufweist. Passt also bitte beim Einbau auf, dass ihr nicht versehentlich + und - vertauscht!

[[ /images/bltouch_switch_cable.jpg | width = 800px ]]

[[ /images/bltouch_10.jpg | width = 800px ]]

### Test 1

Schaltet man den Drucker nun ein, müsste sich die Spitze des Sensors im Sekundentakt ein paar Mal ein- und ausfahren. Tut sie es nicht, ist an der Servo-Verbindung etwas falsch.



## Installation der Firmware

Die Installation kann wie gewohnt über Cura geschehen. Wenn du dir nicht sicher bist, welches Board du hast, versuche es zuerst mit der 1.0 (_10 Markierung) von hier: https://github.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/#downloads

### Test 2

Starte über das Special-Menu das Autoleveling. Nach dem Fahren auf Home hebt die Düse sich an und fährt auf den ersten Punkt bei X40 Y40 und sollte dann die Spitze des Sensors ausfahren. Falls das nicht passiert **SOFORT** den Drucker ausschalten und die Firmware mit der **_11** Markierung probieren. Wenn es dann immer noch nicht klappt, ist die Verkabelung nicht korrekt.

## Ermittlung und Konfiguration des Z-Offsets

Für die nächsten Schritte brauchen wir den Drucker, einen PC und Pronterface


1. Bett aufheizen mit [`M140 S60`](https://marlinfw.org/docs/gcode/M140.html) wobei S60 für 60°C steht.
2. [`G28`](https://marlinfw.org/docs/gcode/G028.html) (Auf Home Position fahren + Endschalter einmessen)
3. [`G90`](https://marlinfw.org/docs/gcode/G090.html) (Absolute Positionierung einschalten)
4. [`G1 Z10`](https://marlinfw.org/docs/gcode/G000-G001.html) (Z Achse anheben)
5. [`G1 X40 Y40 F4000`](https://marlinfw.org/docs/gcode/G000-G001.html) (Mit der Düse auf X40 Y40 fahren)
6. [`M280 P0 S10`](https://marlinfw.org/docs/gcode/M280.html) (BL Touch Stift ausfahren)
7. [`G91`](https://marlinfw.org/docs/gcode/G091.html) (Relative Positionierung aktivieren)
8. Mit [`G1 Z-1`](https://marlinfw.org/docs/gcode/G000-G001.html) bzw. [`G1 Z-0.1`](https://marlinfw.org/docs/gcode/G000-G001.html) oder [`G1 Z-0.02`](https://marlinfw.org/docs/gcode/G000-G001.html) die Düse langsam absenken, bis der Sensor auslöst. NICHT WEITER!
9. Wenn der Sensor ausgelöst hat und blinkt: [`M280 P0 S160`](https://marlinfw.org/docs/gcode/M280.html) (Position vom BLTouch zurücksetzen)
10. [`M114`](https://marlinfw.org/docs/gcode/M114.html) = Aktuelle Position der Düse ermitteln und merken! (z.B. Recv: X:40.00 Y:40.00 Z:1.30 E:0.00 Count X:3200 Y:3200 Z:520)
11. [`G90`](https://marlinfw.org/docs/gcode/G090.html) (Absolute Positionierung einschalten)
12. [`G1 X38 Y15 F4000`](https://marlinfw.org/docs/gcode/G000-G001.html) (BL Touch Sensor an genau dieselbe Position fahren, an der die Düse eben war)
13. [`G91`](https://marlinfw.org/docs/gcode/G091.html) (Relative Positionierung aktivieren)
14. [`M211 S0`](https://marlinfw.org/docs/gcode/M211.html) (Software-Endstops ausschalten)
15. Ein Blatt Papier unter die Düse legen
16. Mit [`G1 Z-1`](https://marlinfw.org/docs/gcode/G000-G001.html) bzw. [`G1 Z-0.1`](https://marlinfw.org/docs/gcode/G000-G001.html) oder [`G1 Z-0.02`](https://marlinfw.org/docs/gcode/G000-G001.html) die Düse langsam absenken, bis sich das Papier nur noch schwer bewegen lässt.
17. [`M114`](https://marlinfw.org/docs/gcode/M114.html) = Aktuelle Position der Düse ermitteln und merken! (z.B. Recv: X:38.00 Y:38.00 Z:0.70 E:0.00 Count X:3200 Y:3200 Z:520)
18. Punkt an dem der Sensor auslöste (10)von dem Punkt, an dem Düse das Bett berührte (17) subtrahieren -> 0,7 - 1,30 = **-0,6 mm** -> Das ist unser Z-Offset.
19. [`M851 Z-0.6`](https://marlinfw.org/docs/gcode/M851.html) (Z-Offset speichern. Achtung! Vorzeichen beachten!)
20. [`M500`](https://marlinfw.org/docs/gcode/M500.html) (Einstellungen im EEPROM sichern)
21. [`G28`](https://marlinfw.org/docs/gcode/G028.html) (Auf Home Position fahren)
22. [`M211 S1`](https://marlinfw.org/docs/gcode/M211.html) (Software-Endstops einschalten)
23. [`G29`](https://marlinfw.org/docs/gcode/G029-abl-bilinear.html) (Das erste Mal das AutoLeveling ausführen. Sicherheitshalber mit Software-Endstops um die Düse im Fehlerfall aufzuhalten)
24. Nach Abschluss entweder mit [`M500`](https://marlinfw.org/docs/gcode/M500.html) das Mesh sichern, oder von nun an über das Special Menu sowohl Z-Offset einstellen als auch jederzeit ein neues AutoLeveling starten.



Ab jetzt muss man nie wieder etwas ändern. Das Autoleveling kann jederzeit ausgeführt werden. Nach dem erfolgreichen Durchlauf wird das erstellte Mesh automatisch gespeichert.

Das war's.

Hier ist das Auto-Leveling in Action zu sehen:

[![BLTouch on Youtube](https://img.youtube.com/vi/CsGuqukLUg4/0.jpg)](https://www.youtube.com/watch?v=CsGuqukLUg4)

## Fehlerbehebung

Wenn alles richtig erscheint und das automatische Leveln startet, jedoch beim zweiten Messpunkt stoppt und in Pronterface die Fehlermeldung "Probing Failed" erscheint, so ist dies ein Indiz dafür, dass der Z-Offset nicht korrekt eingestellt wurde und der Sensor plötzlich einen Punkt erreicht, der unterhalb der Nozzle liegt.

## Nachtrag

Sollte sich dein Sensor an einer anderen Stelle befinden, so kannst du nicht nur den Z, sondern auch X und Y Offset mit dem Gcode **M851** ändern. (Siehe: https://marlinfw.org/docs/gcode/M851.html )

Außerdem ist meine Variante des Einbaus nur eine von Vielen. Wenn du den Servo-Port für etwas anderes benutzt, kannst du auch einen danebenliegenden Pin verwenden. Der muss dann natürlich in der Firmware angepasst werden. Meine vorkompilierten Firmwareversionen beziehen sich immer auf die von mir vorgeschlagene Pinbelegung.


