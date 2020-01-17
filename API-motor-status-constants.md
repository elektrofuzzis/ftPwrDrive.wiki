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

Mit diesen Konstanten können die Motoren an den verschiedenen Motorkommandos angegeben werden. Die Motoren müssen über die Konstanten und nicht mit den Werten 1..4 angegeben werden können. Der Grund ist sehr einfach – die Motornummern sind über Bits codiert und können bei den *-All-Kommandos einfach mit einem binären OR verbunden werden.

<hr>

Use this constants to work with the motors commands. It's recommended to use this constants and not plain values like 1..4. The reason is quite simple - the motors are coded bitwise, so the could be tied together with a binary or.