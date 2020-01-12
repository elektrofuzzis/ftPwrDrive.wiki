<table>
<tr valign="middle">
<td align="center"><img src="https://github.com/elektrofuzzis/ftPwrDrive/blob/master/wikifiles/img/arduino/arduino.png"></td>
<td align="center"><img src="https://github.com/elektrofuzzis/ftPwrDrive/blob/master/wikifiles/img/arduino/ftduino.png"></td>
<td align="center"><img src="https://github.com/elektrofuzzis/ftPwrDrive/blob/master/wikifiles/img/python/python.png"></td>
<td align="center"><img src="https://github.com/elektrofuzzis/ftPwrDrive/blob/master/wikifiles/img/ROBOPro/robopro.png"</td>
</tr>
<tr>
<td colspan="2"><img src="https://github.com/elektrofuzzis/ftPwrDrive/blob/master/wikifiles/img/arduino/microstepping.png"></td>
<td><img src="https://github.com/elektrofuzzis/ftPwrDrive/blob/master/wikifiles/img/python/microstepping.png"></td>
<td><img src="https://github.com/elektrofuzzis/ftPwrDrive/blob/master/wikifiles/img/ROBOPro/microstepping.png"></td>
</tr>
</table>

Beim ftPwrDrive kann der Microstepping-Mode per API festgelegt werden. Der Modus wird für alle vier Motoren gleich gesetzt.  Mit **setMicroStepMode** wird der Modus gesetzt, er kann mit **getMicroStepMode** wieder ausgelesen werden.

Die möglichen Microstepping-Modi sind als [Konstanten](API-microstepping-constants) definiert.

<hr>

Microstepping modes could be set via API. The mode will be used for all stepping motors. **setMicroStepMode** sets the mode, **getMicroStepMode** could be used to read the mode.

Use the microstepping [constants](API-microstepping-constants) to set and get the mode.
