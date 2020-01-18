<table>
<tr valign="middle">
<td align="center"><img src="https://github.com/elektrofuzzis/ftPwrDrive/blob/master/wikifiles/img/arduino/arduino.png"></td>
<td align="center"><img src="https://github.com/elektrofuzzis/ftPwrDrive/blob/master/wikifiles/img/arduino/ftduino.png"></td>
<td align="center"><img src="https://github.com/elektrofuzzis/ftPwrDrive/blob/master/wikifiles/img/python/python.png"></td>
<td align="center"><img src="https://github.com/elektrofuzzis/ftPwrDrive/blob/master/wikifiles/img/ROBOPro/robopro.png"</td>
</tr>
<tr>
<td colspan="2"><img src="https://github.com/elektrofuzzis/ftPwrDrive/blob/master/wikifiles/img/arduino/watchdog.png"></td>
<td><img src="https://github.com/elektrofuzzis/ftPwrDrive/blob/master/wikifiles/img/python/watchdog.png"></td>
<td><img src="https://github.com/elektrofuzzis/ftPwrDrive/blob/master/wikifiles/img/ROBOPro/watchdog.png"></td>
</tr>
</table>

Der ftPwrDrive ist ein eigenständiger Controller, der die gesendeten Verfahrkommandos selbständig ausführt. Wird das übergeordnete Programm auf dem TXT beendet, so erfährt der ftPwrDrive nichts davon. Die Motoren arbeiten die Kommandos weiter ab. Um das Programmende auf dem TXT zu erkennen, kann mit einem Watchdog gearbeitet werden:

<img src="https://github.com/elektrofuzzis/ftPwrDrive/blob/master/wikifiles/img/ROBOPro/snippet10.png">

Der zweite Thread initialisiert den Watchdog und sendet regelmäßig ein keepalive-Signal vom TXT an den ftPwrDrive. Entfällt das keepalive-Signal, da der TXT hart beendet wurde, stoppt der ftPwrDrive nach spätestens 0,5 Sekunden alle Motoren.

Um den Watchdog-Thread bei einem regulären Programmende des Hauptthreads mit zu beenden, muss dort vor dem Programmende das Kommando endWatchdog aufgerufen werden. Dieses Kommando beendet im zweiten Thread die Dauerschleife.

Im Nebeneffekt werden regelmäßig Kommandos über den I²C-Bus an den ftPwrDrive gesendet. Damit wird auch der I²C-Bug des TXT umgangen.

<hr>

**setGearFactor** sets the gear factor used in **setAbsDistanceR** and **setRelDistanceR**.