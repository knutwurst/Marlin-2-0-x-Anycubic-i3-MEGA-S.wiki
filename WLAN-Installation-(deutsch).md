# Installation und Konfiguration eine ESP8266 WLAN Moduls

Dieser Abschnitt basiert auf dem großartigen Projekt [ESP3D](https://github.com/luc-github/ESP3D) von [luc-github](https://github.com/luc-github/) und ermöglicht die relativ einfache Integration von einem ESP Wifi Modul in einen 3D Drucker. Im Normalfall muss man hierzu zwar den USB Port opfern, da man zum Anschluss ein serielles Interface benötigt, doch mit der passenden Firmware kann dies besonders bei Trigorilla Mainboards über ein zweites Hardware-Serial Interface realisiert werden. Außerdem ist man hier nicht auf die bisherige maximale USB-Serial Geschwindigkeit beschränkt, sondern kann das zweite Interface auch etwa doppelt so schnell betreiben, was sogar einen (langsamen) Dateitransfer über WLAN zur SD Karte ermöglicht.

## Was wir benötigen

- Anycubic 3D Drucker mit Knutwurst's MEGA Hybrid Firmware ab [Version 1.3.0 Beta 3](https://github.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/releases)

- [ESP3D Firmware](https://github.com/knutwurst/ESP3D/releases) für das ESP01 Modul.

- [ESP3D-WebUI](https://github.com/luc-github/ESP3D-WEBUI/releases)

- [ESP01 Modul und Breakout Platine](https://s.click.aliexpress.com/e/_AOI1W4). Das Breakoutboard auf das der ESP01 gesteckt wird, beinhaltet nicht nur einen LDO Spannungswandler von 5 auf 3,3 Volt, sondern auch einen Pegelwandler für RX unD TX. Also alles was wir wollen :)

- [ESP01 USB Programmer](https://s.click.aliexpress.com/e/_9g6kNq)

- [20cm Kabel mit Dupont Stecker](https://s.click.aliexpress.com/e/_9Iw3wG).

- [Lötkolben](https://s.click.aliexpress.com/e/_9hpVjk) (Nach Möglichkeit mit T12 Spitzen)

- [Lötzinn mit Flussmittel-Kern](https://s.click.aliexpress.com/e/_AVDM04)

- PC mit USB

- Etwas Zeit

- Optional: [Doppelseitiges Klebepad](https://s.click.aliexpress.com/e/_AXEBLI) um das Modul außen oder Innen an den Drucker zu kleben.

(Die obigen Links sind affiliate-Links zu Aliexpress. Ihr könnte natürlich auch woanders kaufen. Mir ist das nicht wichtig. Aber ihr zahlt ja nicht drauf, wenn ihr die Links benutzt und unterstützt damit dieses Projekt etwas. Danke :) )

## Anschluss der Breakout-Platine

### Löten am EXP1 Header

Der EXP1 Anschluss wird normalerweise für grafische Displays verwendet. Bei Anycubic-Druckern mit Touchscreen ist dieser Anschluss allerdings komplett unbelegt und verbirgt sich meistens unter einer kleinen Aufsteckplatine.

[[ https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/ESP_01.jpg | width = 800px ]]

An diesen Anschluss müssen lediglich 4 Pins angelötet werden. Für UART braucht es RX (empfangen), TX (senden) und eine Stromversorgung. Da die Spannungsversorgung auf dem Board mit 5 Volt arbeitet, kann ein ESP01 jedoch nicht ohne Spannungswandler betrieben werden! Daher das o.g. Breakout-Board, welches diesen schon beinhaltet.

[[ https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/ESP_02.jpg | width = 800px ]]

Nachdem die 4 Leitungen (nach Möglichkeit farblich markiert) angelötet wurden, kann das Board wieder eingebaut werden. Wie man jetzt die Kabel verlegt ist jedem selbst überlassen. Ich habe die Leitungen direkt unter dem Board bis zum USB Anschluss geleitet und dort durch einen der Lüftungslöcher nach außengeführt. Nach Außen deshalb, weil das Gehäuse des Druckers aus Metall ist und den WLAN Empfang sonst stark einschränken könnte.

[[ https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/ESP_03.jpg | width = 800px ]]

Die einzelnen Dupont-Stecker werden nun passend zur Beschriftung jeweils auf RX, TX, 5V und GND gesteckt. 

[[ https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/ESP_04.jpg | width = 800px ]]

Wer will, kann jetzt die Platine am Gehäuse befestigen. Ich habe dazu eines der o.g. Klebepads verwendet. Normales doppelseitiges Klebeband ist zu dünn und die Kontakte auf der Unterseite würden das Gehäuse berühren. Durch das Anbringen des WLAN Moduls außen am Gehäuse ist es später auch nicht nötig, bei Firmewareupdates den Drucker zu öffnen. Einfach das ESP01 Modul abziehen, flashen und wieder einstecken.

[[ https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/ESP_05.jpg | width = 800px ]]

## ESP Firmware Flashen

Um die Firmware zu flashen, verbinden wir den ESP01 mit dem ESP Programmer und stecken diesen an einen freien USB Port. Dazu laden wir uns noch die [ESP3D Firmware für das ESP01 Modul](https://github.com/knutwurst/ESP3D/releases) herunter.

[[ https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/ESP_06.jpg | width = 800px ]]

Welche Software man nun benutzt, um auf den ESP zu schreiben, ist jedem selbst überlassen. Ich verwende hier gern den NodeMCU PyFlasher. Es gibt jedoch [hier eine Anleitung und eine gute Übersicht](https://nodemcu.readthedocs.io/en/latest/flash/). 

[[ https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/ESP01_Flash.jpg | width = 800px ]]

## Mit dem neuen WLAN verbinden

Nach dem Flashen können wir den Programmer umschalten, so dass der ESP01 bootet. Nach etwa 20 Sekunden sollte ein neues Netzwerk namens "ESP3D" zu finden sein.

[[ https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/ESP3D_Inst_01.jpg | width = 500px ]]

## Webinterface installieren

Nachdem wir uns verbunden haben, öffnen wir auf dem Handy oder PC einen Browser und navigieren zu der Adresse http://192.168.0.1/ . Hier werden wir mit dem Einrichtungsassistenten begrüßt, der zuerst nach dem Webinterface für ESP3D verlangt. Dies [laden wir hier herunter](https://github.com/luc-github/ESP3D-WEBUI/releases), entpacken die .zip Datei und laden die darin befindliche **index.html.gz** direkt hoch.

[[ https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/ESP3D_Inst_02.jpg | width = 800px ]]

## Konfiguration

Wichtig ist, die Baudrate auf genau 500.000 zu stellen, da dies die Geschwindigkeit des neuen UART Interfaces des Druckers ist. Danach sollte es möglich sein, die Daten des Druckers auszulesen und zu verändern.

[[ https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/ESP3D_Inst_03.jpg | width = 800px ]]

Falls bei den Einstellungen dies übersehen wurde, kann man aber alle Werte nachträglich noch ändern.

[[ https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/ESP3D_00.jpg | width = 600px ]]

## Fertig

Nachfolgende Bilder zeigen das Webinterface in der Übersicht und in den spezifischen Druckereinstellungen. Sehr hilfreich empfinde ich die Möglichkeit, alle Parameter und auch das Mesh direkt über WLAN jederzeit ändern zu können. 

[[ https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/ESP3D_01.jpg | width = 1280px ]]

[[ https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/ESP3D_02.jpg | width = 800px ]]

[[ https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/ESP3D_03.jpg | width = 800px ]]

[[ https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/ESP3D_04.jpg | width = 800px ]]


***

## Schlusswort

Diese Seite, sowie diverse Einbauanleitungen, häufig gestellte Fragen etc findet man auch im [**Wiki**](https://github.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/wiki)

***


### Wenn dir gefällt, was ich mache, kannst du mir hier einen Kaffee spendieren*: [![Donate](https://img.shields.io/badge/Donate-PayPal-green.svg)](https://paypal.me/oliverkoester)
<sub>*Es muss jetzt keine großzügige Spende sein. Ein paar Cent reichen um mir zu zeigen, wer überhaupt Interesse daran hat und wem die Weiterentwicklung wichtig ist. So bleibt die Motivation da und ich weiß einfach, dass ich nicht für die Tonne programmiere ;)<sub>