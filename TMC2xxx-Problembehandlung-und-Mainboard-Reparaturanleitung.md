# Problembehandlung

> ## _**Ich habe meine Treiber versehentlich falsch herum eingebaut und beim Einschalten qualmte das Mainboard**_

Wenn das passiert ist, muss man sich leider neue Treiber kaufen, da mindestens einer und oftmals sogar mehrere dabei sterben :( Das Trigorilla Mainboard lässt sich aber relativ einfach wiederbeleben, weil in 95% der Fälle nur die Zener-Diode (5,1V 1W Z-Diode) durchbrennt. Sie hat die Kennung **733A** was auch den Typ angibt. Hier kann man jetzt SMD (surface mount device) kaufen, wie z.B. die [16X SMAZ5V1-13-F*](https://amzn.to/2YZyt7m), oder man macht es wie ich und kauft sich ein 100er Pack von den [1N4733 Glas-Dioden*](https://amzn.to/2QTQ1go), knipst die Beinchen ab und lötet sie einfach auf das Board. Die Bauform ist dann zwar nicht ideal, aber die sind einfacher zu bekommen und eben billiger. ;)

*Die mit Sternchen gekennzeichneten Links sind Provisions-Links, auch Affiliate-Links genannt. Niemand ist gezwungen draufzuklicken und darüber zu kaufen, doch wer es macht bringt Amazon dazu, mir ein paar Cent für Werbekosten zu erstatten. Ihr habt davon keinen Nachteil und die Artikel sind auch nicht teurer oder ähnliches.

Folgendes Bild zeigt ein heiles Board mit noch intakter Diode:

[[ https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/diode_closeup.jpg | width = 800px ]]

Wenn diese jedoch abbrennt, entsteht eine kleine Flamme, die aus dem Gehäuse kommt und ein Loch hineinschmilzt:

[[ https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/burnt_diode_closeup.jpg| width = 800px ]]

Also löten wir die alte defekte Diode aus, nehmen eine neue aus der Tüte, schneiden die Beinchen so ab, dass sie nicht zu lang sind und löten sie auf das Board.

[[ https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/1N4733.jpg| width = 800px ]]

Achtet bitte auf die Polarität. Der schwarze Balken muss nach links zeigen, so wie auf dem Foto zu sehen ist.

[[ https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/new_diode_closeup.jpg | width = 800px ]]

Das war's. Das Board sollte jetzt wieder laufen. Wenn nicht, könnte noch eine Sicherung defekt sein (über der Diode), aber das ist beim Treibereinbau eher selten.


***


> ## _**Wie teste ich, ob meine Motortreiber noch heil sind?**_

Das kann man nur testen, indem man sie einbaut. Jedoch kann man mit drei simplen Tests herausfinden, ob es schädlich für das Mainboard ist, wenn man sie einbaut.

**1. Sichtkontrolle**

Ein sicheres Indiz für einen defekten Treiber ist ein Brandloch oder eine Verfärbung des Chips, ähnlich wie bei der verbrannten Z-Diode. Alles was nicht zu 100% sauber aussieht, kann aussortiert werden.

[[ https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/burnt_stepper.jpg | width = 800px ]]


**2. Widerstand der Motor-Stromversorgung messen**

Um sicherzugehen, dass wir keinen Kurzschluss im Treiber haben, der uns die Sicherungen zerschießt oder schlimmstenfalls das ganze Board, prüfen wir einfach den Widerstand zwischen **GND** und **VMOT** (die Bezeichnungen können sich ändern, aber die Pins sind immer die selben). Hier sollte der Widerstand sehr hoch sein (im Megaohm-Bereich) und nicht in Richtung 0 (Kurzschluss) gehen. Es macht auch immer Sinn, ALLE Treiber zu vergleichen. Sind die Werte alle identisch, sieht es gut aus... weicht einer ab, wird er defekt sein.

[[ https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/stepper_vmot_gnd.jpg| width = 800px ]]

**2. Widerstand der Treiber-Stromversorgung messen**

Das selbe Spiel, wie bei VMOT, nur diesmal am VDD-Pin. Der Wert sollte messbar im Kiloohm-Bereich liegen. Wird hier 0 Ohm oder "unendlich" angezeigt, ist der Treiber für die Tonne.

[[ https://raw.githubusercontent.com/knutwurst/Marlin-2-0-x-Anycubic-i3-MEGA-S/master/images/stepper_vdd_gnd.jpg| width = 800px ]]