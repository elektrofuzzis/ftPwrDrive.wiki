# Einleitung
Der ftPwrDrive ist ein Schrittmotor- und Servocontroller, der für den Betrieb mit den fischertechnik Controllen TX und TXT sowie dem ftDuino designed wurde. Durch die Ansteuerung über den I²C-Bus kann er genauso einfach in jedem Arduino1- oder
Raspberry-Projekt eingesetzt werden.

![](https://github.com/elektrofuzzis/ftPwrDrive/wiki/img/ftPwrDrive.png)

Der Controller selbst basiert auf einem Arduino Leonardo und hat die notwendige Elektronik zur Ansteuerung von Schrittmotoren, Servos und Endlagenschaltern integriert. Über den I²C-Bus erhält der ftPwrDrive von einem Mastercontroller wie dem TXT Befehle zu Ansteuerung seiner Hardware. So schickt z.B. der Mastercontroller an den ftPwrDrive das Kommando den Motor M1 um 10.000 Schritte zu verfahren. Der Mastercontroller kann nach diesem Kommando sein Programm fortsetzen, die
Firmware des ftPwrDrive führt das Kommando aus und bewegt den Motor autark. Auch wenn Sie jetzt so schnell wie möglich Ihren ersten Motor anschließen möchten, nehmen Sie sich bitte etwas Zeit um zunächst die Arbeitsweise von Schrittmotoren
und Servos sowie die Anschlüsse des ftPwrDrive kennenzulernen.