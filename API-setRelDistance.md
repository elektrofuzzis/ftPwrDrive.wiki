<table>
<tr valign="middle">
<td align="center"><img src="https://github.com/elektrofuzzis/ftPwrDrive/blob/master/wikifiles/img/arduino/arduino.png"></td>
<td align="center"><img src="https://github.com/elektrofuzzis/ftPwrDrive/blob/master/wikifiles/img/arduino/ftduino.png"></td>
<td align="center"><img src="https://github.com/elektrofuzzis/ftPwrDrive/blob/master/wikifiles/img/python/python.png"></td>
<td align="center"><img src="https://github.com/elektrofuzzis/ftPwrDrive/blob/master/wikifiles/img/ROBOPro/robopro.png"</td>
</tr>
<tr>
<td colspan="2"><img src="https://github.com/elektrofuzzis/ftPwrDrive/blob/master/wikifiles/img/arduino/setRelDistance.png"></td>
<td><img src="https://github.com/elektrofuzzis/ftPwrDrive/blob/master/wikifiles/img/python/setRelDistance.png"></td>
<td><img src="https://github.com/elektrofuzzis/ftPwrDrive/blob/master/wikifiles/img/ROBOPro/setRelDistance.png"></td>
</tr>
</table>

Mit **setRelDistance** wird die Sollposition in relativen Koordinaten für einen Motor gesetzt. Das Kommando startet nicht die Bewegung, diese muss mit **startMoving** ausgelöst werden. Die Angabe der Sollposition erfolgt in Schritten.

**setRelDistanceAll** hat die gleiche Funktion, nur dass hier die Sollpositionen für alle Motoren gleichzeitig gesetzt werden.

Die Motoren sind als [Konstanten](API-motor-constants) definiert.

<hr>

**setRelDistance** sets the target position of a motor in relative coordinates. The command doesn't start the motor at all, **startMoving** starts a motor with all set parameters. The units of the target position are steps.

**setRelDistanceAll** is the same, but it sets the target porsition for all motors.

Use the motor [constants](API-motor-constants).
