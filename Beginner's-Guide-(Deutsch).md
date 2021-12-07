# Einsteiger-Leitfaden

## Inhalt:

* [1. Identifikation des Druckers](#1-identifikation-des-druckers)
* [2. Identifikation des Displays](#2-identifikation-des-displays)
* [3. Identifikation des Mainboards](#3-identifikation-des-mainboards)
* [4. Download der richtigen Firmware](#4-download-der-richtigen-firmware)
* [5. Installation der Firmware](#5-installation-der-firmware)
* [6. Grundeinstellungen laden](#6-grundeinstellungen-laden)
* [7. Slicer (Cura) einstellen](#7-slicer-cura-einstellen)
* [8. Start- und Endcode](#8-start--und-endcode)
* [9. Extruder kalibrieren](#9-extruder-kalibrieren)
* [10. PID Tuning](#10-pid-tuning)
 

## 1. Identifikation des Druckers
Diese Firmware arbeitet auf vielen 3D Druckern der Marke Anycubic, in welchen ein "Trigorilla" Mainboard mit einem Atmega2560 verbaut wurde.

Unterstützt werden aktuell (Stand November 2021):
- **i3 Mega** (erste Generation mit nur einem Z-Endschalter)

[[ https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/MegaM.jpg | width = 200px ]]

- **i3 Mega** (zweite Generation mit zwei Z-Endschaltern)

[[ https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/MegaM.jpg | width = 200px ]]

- **Mega S** (erste Generation mit Anycubic 1.0 Display)

[[ https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/MegaS.jpg | width = 200px ]]

- **Mega S** (zweite Generation mit Anycubic 0.0.2 Display)

[[ https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/MegaS2.jpg | width = 200px ]]

- **Mega X** (erste Generation mit DWIN/DGUS II Display)

[[ https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/MegaX.jpg | width = 200px ]]

- **Mega X** (zweite Generation mit Anycubic 0.0.2 Display)

[[ https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/MegaX.jpg | width = 200px ]]

- **Mega Pro** (Mega S mit Laser, BMG Extruder und TMC Treibern auf X und Y. Als Display kommt immer das Anycubic 0.0.2 zum Einsatz)

[[ https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/MegaPro.jpg | width = 200px ]]

- **Chiron** (erste Generation mit Anycubic 1.0 Display)

[[ https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/Chiron1.jpg | width = 200px ]]

- **Chiron** (zweite Generation mit Anycubic 0.0.2 Display)

[[ https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/Chiron2.jpg | width = 200px ]]

- **4MAX** (kurzzeitig verfügbare Version aus Metall mit 210x210x300mm Bauvolumen)

[[ https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/4MAX.jpg | width = 200px ]]

- **4MAX Pro** (erste Generation aus Plastik mit 270x210x190mm Bauvolumen)

[[ https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/4MAXPro.jpg | width = 200px ]]

- **4MAX Pro v2** (zweite Generation des 4MAX mit BMG Direktextruder und Anycubic 0.0.2 Display)

[[ https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/4MAXPro.jpg | width = 200px ]]

Bei jedem Drucker ist es möglich, diesen im Originalzustand zu betreiben, oder [alle Schrittmotortreiber gegen TMC22xx auszutauschen](https://github.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/wiki/Schrittmotortreiber-gegen-TMC2xxx-tauschen). Außerdem lassen sich bei allen Druckern der MEGA Serie recht einfach [Autoleveling-Sensoren wie den BLTouch](https://github.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/wiki/BLTouch-Installation-(deutsch)) nachrüsten. Ebenso ist es seit Version 1.3.0 möglich, zusätzlich ein [WLAN-Modul zu integrieren](https://github.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/wiki/WLAN-Installation-(deutsch)) und so den Drucker komplett über ein Webinterface zu steuern. 

Sollte eines dieser Upgrades auf den eigenen Drucker zutreffen, muss hierfür jeweils eine spezielle Firmwareversion installiert werden.

## 2. Identifikation des Displays

Wie oben ersichtlich gibt es verschiedene Drucker mit verschiedenen Displays. Um herauszufinden, welches man besitzt, reicht es den Drucker einzuschalten und sich die Farben, Schriftarten und eventuell vorhandene Animationen anzuschauen. Detailinformationen zu den einzelnen Displays gibt es [hier](https://github.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/wiki/Types-of-Anycubic-Touchscreens).

### 2.1 Das Anycubic 1.0 Display

Direkt nach dem Einschalten erkennt man es sofort. Der Hintergrund ist weiß, die Schrift blau. Dieses Display wurde lange Zeit im i3 Mega, Mega S und Chiron verbaut und funktioniert sehr zuverlässig und schnell. Probleme bei der Bedienung sind nicht bekannt.

![manual_anycubic_main](https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/manual_anycubic_main.jpg)

Klickt man auf "Tools" im Hauptmenü, so kommt man auf eine einzelne Seite, welche alle Zusatzfunktionen beinhaltet. Teilweise verstecken sich noch Funktionen hinter einzelnen Schaltflächen, aber abgesehen von großen rechteckigen blauen Schaltflächen gibt es keine Interaktionsmöglichlkeit.

![manual_anycubic_setup](https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/manual_anycubic_setup.jpg)

Installiert man diese Firmware, so wird auch das Special-Menu problemlos angezeigt.

![manual_anycubic_specialmenu](https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/manual_anycubic_specialmenu.jpg)

### 2.2 Das originale DWIN/DGUS II Display

Nach dem Einschalten erhält man eine aufwendige Boot-Animation (auf dem Mega X mit MP3 Sound) und es fällt die recht hohe Auflösung und die etwas weichgezeichnete Darstellung auf. Der "Ready" Schriftzug ist sauber und gefiltert.

![manual_dgus2_main](https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/manual_dgus2_main.jpg)

Klickt man auf "Tools" im Hauptmenü, so werden Unterschiede zum Anycubic 1.0 Display deutlich. Das Menü unterteilt sich in mehrere Seiten und der Pfeil, mit welchem man die Seiten wechseln kann, ist animiert.

![manual_dgus2_setup](https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/manual_dgus2_setup.jpg)

Das Special-Menu ist gestochen scharf, reagiert schnell, verhält sich jedoch manchmal verzögert, da dieses Display langsamer mit dem Mainboard kommuniziert, als das Anycubic 1.0.

![manual_dgus2_specialmenu](https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/manual_dgus2_specialmenu.jpg)

### 2.3 Das Anycubic 0.0.2 Display (DGUS Klon)

Schaltet man einen Drucker mit diesem Display ein, erhält man eine ähnliche Boot-Animation wie vom Mega X, jedoch mit weniger Bildern pro Sekunde. Der "Ready" Schriftzug ist sehr scharf, aber kantig und nicht wie beim DGUS II geglättet. 

![manual_dgus_main](https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/manual_dgus_main.jpg)

Klickt man auf "Tools" im Hauptmenü, sieht man wie sehr sich das Menü an die Struktur des DGUS II anlehnt (da die Grafiken vermutlich ebenso mit dem DWIN Toolset gebaut wurden). Allerdings fehlen jegliche Animationen. Außerdem gibt es keinen MP3 Sound, sondern nur ein leises Piepen.

![manual_dgus_setup](https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/manual_dgus_setup.jpg)

Das Special-Menu bei diesem Display hat eine Besonderheit: Da dieses Display es nicht erlaubt, beliebigen Text in die Datei-Liste zu schreiben, mussten virtuelle Dateien erzeugt werden, welche sogar die .gcode Endung besitzen und bei einem Druck auf die Aktualisieren-Schaltfläche geladen werden um Menü-Funktionen auszuführen. Da sich die Handhabung programmatisch grundlegend von den beiden Vorgänger-Displays unterscheidet, muss hierfür eine spezielle Firmwareversion verwendet werden, welche man an dem Text "_DGUS" im Dateinamen erkennt.

![manual_dgus_specialmenu](https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/manual_dgus_specialmenu.jpg)

### 2.4 Zusammenfassung:
- Anycubic 1.0 Display -> Normale Firmware
- Original DGUS II Display -> Normale Firmware
- **Anycubic 0.0.2 DGUS Clone Display -> _DGUS Firmware**

## 3. Identifikation des Mainboards

Dieser Abschnitt ist im Grunde nur relevant, wenn man einen BLTouch, oder vergleichbaren Autoleveling-Sensor verbaut hat, und diesen über den Servo-Anschluss der Hauptplatine betreibt. Wer keinen BLTouch o.ä. verbaut hat, kann diesen gesamten Abschnitt überspringen und gleich mit Punkt 4 weitermachen. Allerdings empfehle ich trotzdem, den eigenen Drucker einmal zu öffnen um zumindest die Schrauben der Hauptzuleitungen an der Hauptplatine nachzuziehen.

### Trigorilla 1.0

Die erste Version des Trigorilla Mainboards wurde bis Mitte 2019 verbaut. Erkennbar ist es am Trigorilla-Logo ohne Versionsnummer und an den blauen kleinen Klemmen für die Stromversorgung.

Pinbelegung des Servo Ports: 
- `SERVO0_PIN 7`
- `SERVO1_PIN 6`
- `SERVO2_PIN 5`
- `SERVO3_PIN 4`

![trigorilla_1_0](https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/trigorilla_1_0.jpg)

### Trigorilla 1.1

Die zweite Version des Trigorilla Mainboards wurde bis Ende 2019 verbaut. Erkennbar ist es am Trigorilla-Logo mit der Versionsnummer 1.1 und an den blauen kleinen Klemmen für die Stromversorgung. **Dies ist (soweit mir bekannt ist) die einzige Mainboard-Version mit einer anderen Pinbelegung des Servo-Anschlusses!**

Pinbelegung des Servo Ports: 
- `SERVO0_PIN 5`
- `SERVO1_PIN 4`
- `SERVO2_PIN 11`
- `SERVO3_PIN 6`

![trigorilla_1_1](https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/trigorilla_1_1.jpg)

### Trigorilla 0.0.2

Die dritte Version des Trigorilla Mainboards wurde bis Mitte 2020 verbaut. Erkennbar ist es am fehlenden Logo und der Versionsnummer 0.0.2 und an den grünen großen Klemmen für die Stromversorgung. Hier wurde die Pinbelegung für den Servo-Anschluss wieder auf die Ursprüngliche gelegt, so dass dieses Board sich wie ein Trigorilla 1.0 verhält. 

Pinbelegung des Servo Ports: 
- `SERVO0_PIN 7`
- `SERVO1_PIN 6`
- `SERVO2_PIN 5`
- `SERVO3_PIN 4`

![trigorilla_002](https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/trigorilla_002.jpg)


### Trigorilla 0.0.3

Die dritte Version des Trigorilla Mainboards wird bis heute verbaut. Erkennbar ist es am neuen Trigorilla+ Logo und der Versionsnummer 0.0.3 und an den grünen großen Klemmen für die Stromversorgung. Außerdem ist die Display-Hub Platine in das Board integriert, so dass das Display und der SD Kartenleser mit einem Flachbandkabel direkt angeschlossen werden können. Die Pinbelegung für den Servo-Anschluss hat sich wieder nicht geändert, so dass auch dieses Board sich wie ein Trigorilla 1.0 verhält.

Pinbelegung des Servo Ports: 
- `SERVO0_PIN 7`
- `SERVO1_PIN 6`
- `SERVO2_PIN 5`
- `SERVO3_PIN 4`

![trigorilla_003](https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/trigorilla_003.jpg)



## 4. Download der richtigen Firmware

Nachdem wir jetzt die unterschiedlichen Drucker und auch die von Anycubic verbauten Displays kennen, ist es nicht mehr schwer, die passende Firmware zu finden. Ein Beispiel zur passenden Firmware befindet sich weiter unten.

`_1G` steht für die erste Generation des i3 Mega mit nur einem Z Endstop. Diese Firmware ist nicht für den normalen i3 Mega geeignet!

`_S` steht für den Mega S mit dem Titan Extruder.

`_P` steht für den Mega P mit dem BMG Extruder.

`_X` steht für den Mega X.

`_TMC` steht für Trinamic TMC Motortreiber. Hierbei wird die Drehrichtung der Motoren invertiert und außerdem die Ansteuerung der Motoren für TMC Treiber optimiert.

`_DGUS` steht für das "neue" blau/gelbe DGUS Klon Display, welches sonst kein Special-Menü anzeigen kann.

`_BLT` steht für die BL-Touch Version mit Autoleveling-Sensor. Das manuelle Mesh-Leveling ist hier deaktiviert.

`_10` steht für das Trigorilla_14 v1.0 Mainboard, welches normalerweise der Standard sein sollte. (nur für BLTouch relevant)

`_11` steht für das Trigorilla_14 v1.1 Mainboard, bei welchem sich die Pinbelegung für den Servo-Port geändert hat. (nur für BLTouch relevant)


### Beispiel 1:

Als erstes Beispiel nehmen wir einen Anycubic i3 Mega der zweiten Generation mit 2 Z-Endstops, so wie sie bei jedem anderen Mega-Drucker auch verwendet werden. Die aktuelle Firmwareversion setzt sich immer aus 3 Zahlen zusammen, welche von einem Punkt getrennt werden. Für dieses Beispiel nehme ich die Version 1.2.0, da dies zu diesem Zeitpunkt (Juli 2021) die aktuelle ist.

Die passende Firmware wäre also für einen völlig unangetasteten i3 Mega die **MEGA_1.2.0.hex**.

Handelt es sich jedoch um einen der ersten i3 Mega Drucker, welche mit nur einem Endschalter an der Z-Achse ausgeliefert wurden, so müssen wir die Firmware für die erste Generation nehmen: **MEGA_1G_1.2.0.hex**.

Analog dazu verändert oder erweitert sich der Dateiname in Abhängigkeit der gewünschten Funktionen.

### Beispiel 2:
 
Ein Anycubic Mega S der zweiten Generation, bei dem alle Motortreiber durch TMC2208 ersetzt wurden und welcher ein Display besitzt, welches sich eindeutig als Anycubic 0.0.2 identifizieren lässt (Blauer Hintergrund, keine Animationen, Gelbe Schrift). Außerdem wurde ein BLTouch Sensor nach Anleitung installiert und an einem Trigorilla 0.0.2 angeschlossen: **MEGA_S_DGUS_TMC_BLT_10_1.2.0.hex**

Jetzt wissen wir, welche Firmware wir brauchen und laden sie herunter:

[**DOWNLOAD**](https://github.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/releases)


## 5. Installation der Firmware

Nachdem wir nun herausgefunden haben, welche Firmware für unseren Drucker passt, kann diese sehr einfach über die Firmware-Update Funktion von Cura installiert werden. Dazu schließen wir alle Programme die möglicherweise noch auf den Drucker zugreifen, verbinden den Drucker via USB mit dem PC und öffnen Ultimaker Cura.

Im ersten Schritt öffnen wir das Dropdown-Menü mit den Druckern, und klicken hier auf "Manage Printers"

![install_cura_01](https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/install_cura_01.jpg)

Im Fenster, was sich geöffnet hat, wählen wir unseren Drucker aus und klicken auf "Update Firmware"

![install_cura_02](https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/install_cura_02.jpg)

Ist der Drucker korrekt mit dem PC verbunden, lässt sich der "Upload Custom Firmware" Button betätigen und die eben heruntergeladene .hex Datei auswählen.

![install_cura_03](https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/install_cura_03.jpg)

Das Update erfolgt danach automatisch und nach Abschluss startet der Drucker neu.

![install_cura_04](https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/install_cura_04.jpg)

Die Firmware ist nun installiert und kann verwendet werden.

## 6. Grundeinstellungen laden

Nachdem die Firmware das erste Mal installiert wurde, müssen die Grundeinstellungen geladen werden. Dies ist notwendig, weil in dieser Custom Firmware ein beschreibbarer Speicher (EEPROM) des Mainboards verwendet wird, in dem wir einzelne Einstellungen speichern können. Diese Einstellungen werden immer beim Einschalten ausgelesen und werden immer an der selben Stelle erwartet. Schreibt nun eine andere Firmware an diesen Bereich Daten, so kann dies zu einem Fehlverhalten des Druckers führen, wenn man nicht wenigstens ein mal am Anfang den Speicher initialisiert.

Dies machen wir, indem wir in das neue Spezial Menü (Special Menu) gehen. Dies befindet sich im "Print" Menü, in dem normalerweise die gcode-Dateien aufgelistet werden, welche sich auf der SD Karte befinden.

Um einzelne Menüpunkte zu bestätigen, drückt man nun nicht wie gewohnt auf die "Print" Schaltfläche, sondern auf den Kreis zum aktualisieren.

![manual_specialmenu_open](https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/manual_specialmenu_open.jpg)

Im Special Menu wählen wir jetzt zuerst "Load FW Defaults" (Firmware Grundeinstellungen) und bestätigen mit dem Kreis. Das Ausführen wird mit einem Piepton quittiert.

![manual_specialmenu_saveeeprom](https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/manual_specialmenu_saveeeprom.jpg)

Danach können wir die gerade geladenen Einstellungen speichern und somit das Setup abschließen. Hierzu wählen wir "Save EEPROM" und bestätigen wieder mit dem Kreis. Auch hier ertönt ein Piepton.

Die Grundeinstellung ist somit abgeschlossen und theoretisch kann nun schon gedruckt werden.

## 7. Slicer (Cura) einstellen

Diese Custom Firmware bietet einige Neuerungen im Druckverhalten und reizt außerdem die physischen Grenzen des Druckers aus, ohne ihn zu beschädigen.

Hierzu sind folgende Einstellungen sehr wichtig:

### Größe des Druckbetts (NUR bei Mega S und Mega Pro!)

Der Mega S und der Mega P besitzen ein größeres Druckbett (240x220 mm) worauf die Glasplatte mit seitlichen Klammern befestigt ist. Der Druckkopf bzw die Düse kann zwar nicht das gesamte Bett abfahren und jede Ecke erreichen, jedoch ist es möglich, größer als 210x210mm zu drucken, da die Hardware es zulässt. Darum erlaubt die Firmware bei diesen beiden Druckern einen größeren Bauraum zu verwenden als vom Hersteller angegeben ist.

Folgende Werte müssen also eingetragen werden, um dies auch zu nutzen und das Bauteil wieder in der Mitte des Bettes zu platzieren:

`X (Width) = 225 mm`

`Y (Depth) = 220 mm`

`Z (Height) = 210 mm`

[[ https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/bed_size_cura.jpg | width = 800px ]]

### Auflösung und Abweichung

Um das beste Druckergebnis zu erzielen, was mit einem 16 MHz Atmel Mikrocontroller, wie er auf dem Trigorilla Mainboard verbaut ist, möglich ist, muss die Auflösung und Abweichung im Slicer begrenzt werden. Die Werte, welche das Standard-Profil von Cura für den i3 Mega bereitstellt, sind nicht an die Rechenleistung angepasst und können bei langgezogenen Kurven zu Stottern und unschönen Blobs führen. Prusa selbst gibt daher eine noch niedrigere Auflösung für den Prusa i3 vor, doch die nachfolgenden Werte haben sich als ideal herausgestellt.

[[ https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/max_resolution_cura.jpg | width = 600px ]]

### Maximale Geschwindigkeit des Lüfters

Der Bauteillüfter, welcher direkt unter die Düse bläst um das Filament zu kühlen, wird über Pulsweitenmodulation (PWM) in der Geschwindigkeit geregelt. Hinter dem komplizierten Begriff steckt ein einfaches Verfahren: In regelmäßigen Abständen (PWM Frequenz) wird für eine Gewisse Zeitspanne (PWM-Arbeitszyklus) die Stromzufuhr (12V) eingeschaltet. Nach dieser Zeitspanne wird der Strom wieder abgeschaltet. Je länger die EIN-Phase ist, desto schneller dreht der Lüfter.

Anycubic hat in der Originalfirmware diesen maximalen PWM-Arbeitszyklus auf den Wert **0.7** begrenzt bzw. jeglichen eingestellten Wert mit 0.7 multipliziert. Somit drehte ein auf 100% eingestellter Lüfter lediglich mit 70% seiner möglichen Leistung.

In dieser Firmware gibt es diese Sperre nicht, so dass es problemlos möglich ist, andere (leisere) Lüfter zu verbauen, die mit vollen 12 Volt dauerhaft betrieben werden können. 

Dies hat jedoch zur Folge, dass der Originallüfter von Anycubic nun 30% schneller dreht, als er eigentlich sollte und somit das Bauteil eventuell viel zu stark abkühlen lässt. Da auch der Luftstrom nicht Ideal ist, kann es vorkommen, dass die Düse zu stark abgekühlt wird, und somit Temperaturfehler im Druck auftreten. 

**Aus diesem Grund darf im Slicer der Lüfter nicht über 70% eingestellt werden!**

[[ https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/max_fanspeed_cura.jpg | width = 600px ]]

## 8. Start- und Endcode

Dieser Schritt ist optional. Wer möchte, kann sich hier meinen persönlichen Start- und Endcode für Cura anschauen. Die Erklärung befindet sich in den Kommentaren. Wenn ein Gcode unklar ist, empfehle ich, die offizielle Marlin-Dokumentation (auch dort verlinkt) zu lesen.

https://github.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/wiki/Cura-Start--and-Endcode-with-preheat-and-purge-line

## 9. Extruder kalibrieren

Auch dieser Schritt ist optional und sollte nur durchgeführt werden, wenn der Extruder verändert oder gewechselt wurde. Im Normalfall sind alle gängigen Extruder schon in der Firmware eingetragen. Sollte man aber feststellen, dass deutlich zu viel oder zu wenig Filament gefördert wird, kann man den Extruder noch kalibrieren.

Hierzu gibt es im Internet viele Anleitungen, doch im Grunde kann man jede Aussage auf ein Minimum zusammendampfen:

> G92 E0 (Extruder auf 0 setzen)

> G1 E100 (100mm Filament fördern)

Wenn jetzt statt der angegebenen 100mm zu viel oder zu wenig gefördert wird, verändert man mit folgenden Befehlen die Mikroschritte, die man für einen Millimeter benötigt.

> M92 Exx.x (neuen Wert setzen)
> M500 (speichern)

## 10. PID Tuning

Dieser Punkt ist ebenso optional!

Der PID Controller (proportional–integral–derivative controller) steuert zuverlässig die Heizung von Bett und Düse. Durch das "Tuning" werden die von mir voreingestellten Werte überschrieben und die Heizung neu eingemessen. Dies ist wichtig, wenn man deutlich höhere Temperaturen druckt und dadurch eventuell Schwankungen entstehen.

Das Standard-PID-Tuning kann direkt aus dem Special-Menu ausgeführt werden und **dauert mehrere Minuten**. Ein Piepen bestätigt das erfolgreiche Tuning.

![manual_specialmenu_pid](https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/manual_specialmenu_pid.jpg)

Es ist aber wichtig zu wissen, dass unter gewissen Umständen (sehr hohe oder sehr niedrige Umgebungstemperatur) das PID Tuning das Heizverhalten sogar verschlechtert. Hier ist es dann notwendig, die Default/Standard Werte wieder zu laden.

***

## Schlusswort

Diese Seite, sowie diverse Einbauanleitungen, häufig gestellte Fragen etc findet man auch im [**Wiki**](https://github.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/wiki)

***
