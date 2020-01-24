<table>
<tr valign="middle">
<td align="center"><img src="https://github.com/elektrofuzzis/ftPwrDrive/blob/master/wikifiles/img/arduino/arduino.png"></td>
<td align="center"><img src="https://github.com/elektrofuzzis/ftPwrDrive/blob/master/wikifiles/img/arduino/ftduino.png"></td>
<td align="center"><img src="https://github.com/elektrofuzzis/ftPwrDrive/blob/master/wikifiles/img/python/python.png"></td>
<td align="center"><img src="https://github.com/elektrofuzzis/ftPwrDrive/blob/master/wikifiles/img/ROBOPro/robopro.png"</td>
</tr>
<tr>
<td colspan="2"><img src="https://github.com/elektrofuzzis/ftPwrDrive/blob/master/wikifiles/img/arduino/getState.png"></td>
<td><img src="https://github.com/elektrofuzzis/ftPwrDrive/blob/master/wikifiles/img/python/getState.png"></td>
<td><img src="https://github.com/elektrofuzzis/ftPwrDrive/blob/master/wikifiles/img/ROBOPro/getState.png"></td>
</tr>
</table>

Das Kommando gibt das Statusregister des Motors zurück. Es setzt sich aus mehreren Flags zusammen:
* endStop - ist das Flag gesetzt, so ist der Endlagenschalter aktiv.
* emergencyStop - ist das Flag gesetzt, so ist der Notausschalter aktiv.
* isMoving - ist das Flag gesetzt, so ist der Motor in einer Verfahrbewegung aktiv.
* isHoming - ist das Flag gesetzt, so führt der Motor die **homing**-Prozedur aus.

<hr>

Returns the state of a motor. The state is a bitmap of several flags:
* endStop - if set, the end stop switch is active.
* emergencyStop - if set, the emercency stop switch is active.
* isMoving - if set, the motor is running.
* isHoming - if set, the motor is running the **homing**-procedure.
