<table>
<tr valign="middle">
<td align="center"><img src="https://github.com/elektrofuzzis/ftPwrDrive/blob/master/wikifiles/img/arduino/arduino.png"></td>
<td align="center"><img src="https://github.com/elektrofuzzis/ftPwrDrive/blob/master/wikifiles/img/arduino/ftduino.png"></td>
<td align="center"><img src="https://github.com/elektrofuzzis/ftPwrDrive/blob/master/wikifiles/img/python/python.png"></td>
<td align="center"><img src="https://github.com/elektrofuzzis/ftPwrDrive/blob/master/wikifiles/img/ROBOPro/robopro.png"</td>
</tr>
<tr>
<td colspan="2"><img src="https://github.com/elektrofuzzis/ftPwrDrive/blob/master/wikifiles/img/arduino/motor_status_const.png"></td>
<td><img src="https://github.com/elektrofuzzis/ftPwrDrive/blob/master/wikifiles/img/python/motor_status_const.png"></td>
<td><img src="https://github.com/elektrofuzzis/ftPwrDrive/blob/master/wikifiles/img/ROBOPro/motor_status_const.png"></td>
</tr>
</table>

Mit diesen Konstanten kann der Status einer Achse mit **getStatus** überprüft werden.
* ISMOVING - der Motor ist gerade in Bewegung.
* ENDSTOP - der Endlagenschalter des Motors wurde ausgelöst.
* EMERGENCYSTOP - der Notausschalter wurde ausgelöst.
* HOMING - die Homingprozedur arbeitet.

<hr>

Use this contants to check a motors status with **getStatus**.
* ISMOVING - the motor is actually moving.
* ENDSTOP - the endstop switch was activated.
* EMERGENCYSTOP - the emergency stop switch was activated.
* HOMING - the motor is processing the homing procedure.
