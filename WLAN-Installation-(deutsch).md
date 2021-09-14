# Installation und Konfiguration eine ESP8266 WLAN Moduls

Dieser Abschnitt basiert auf dem großartigen Projekt [ESP3D](https://github.com/luc-github/ESP3D) von [luc-github](https://github.com/luc-github/) und ermöglicht die relativ einfache Integration von einem ESP Wifi Modul in einen 3D Drucker. Im Normalfall muss man hierzu zwar den USB Port opfern, da man zum Anschluss ein serielles Interface benötigt, doch mit der passenden Firmware kann dies besonders bei Trigorilla Mainboards über ein zweites Hardware-Serial Interface realisiert werden. Außerdem ist man hier nicht auf die bisherige maximale USB-Serial Geschwindigkeit beschränkt, sondern kann das zweite Interface auch etwa doppelt so schnell betreiben, was sogar einen (langsamen) Dateitransfer über WLAN zur SD Karte ermöglicht.

## Was wir benötigen

- Anycubic 3D Drucker mit [Knutwurst's Hybrid Firmware ab Version 1.3.0 Beta 3](https://github.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/releases)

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

### ESP Firmware Flashen

### Webinterface installieren

### Konfiguration

[[ https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/ESP_01.jpg | width = 800px ]]

[[ https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/ESP_02.jpg | width = 800px ]]

[[ https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/ESP_03.jpg | width = 800px ]]

[[ https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/ESP_04.jpg | width = 800px ]]

[[ https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/ESP_05.jpg | width = 800px ]]

[[ https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/ESP3D_00.jpg | width = 800px ]]

[[ https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/ESP3D_01.jpg | width = 800px ]]

[[ https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/ESP3D_02.jpg | width = 800px ]]

[[ https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/ESP3D_03.jpg | width = 800px ]]

[[ https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/ESP3D_04.jpg | width = 800px ]]


