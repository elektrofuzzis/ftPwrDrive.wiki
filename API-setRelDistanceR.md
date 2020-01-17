<table>
<tr valign="middle">
<td align="center"><img src="https://github.com/elektrofuzzis/ftPwrDrive/blob/master/wikifiles/img/arduino/arduino.png"></td>
<td align="center"><img src="https://github.com/elektrofuzzis/ftPwrDrive/blob/master/wikifiles/img/arduino/ftduino.png"></td>
<td align="center"><img src="https://github.com/elektrofuzzis/ftPwrDrive/blob/master/wikifiles/img/python/python.png"></td>
<td align="center"><img src="https://github.com/elektrofuzzis/ftPwrDrive/blob/master/wikifiles/img/ROBOPro/robopro.png"</td>
</tr>
<tr>
<td colspan="2"><img src="https://github.com/elektrofuzzis/ftPwrDrive/blob/master/wikifiles/img/arduino/setRelDistanceR.png"></td>
<td><img src="https://github.com/elektrofuzzis/ftPwrDrive/blob/master/wikifiles/img/python/setRelDistanceR.png"></td>
<td><img src="https://github.com/elektrofuzzis/ftPwrDrive/blob/master/wikifiles/img/ROBOPro/setRelDistanceR.png"></td>
</tr>
</table>

Mit **setRelDistanceR** wird ähnlich wie bei **setARelDistance** ein Verfahrziel in relativen Koordianten vorgegeben. Während bei **setRelDistance** die Koordinaten in Schritten angegeben werden, nutzt **setRelDistanceR** echte Einheiten.
<br>


Um **setAbsDistanceR** zu nutzen, muss zunächst mit **setGearFactor** der Getriebefaktor festgelegt werden. Der Getriebefaktor ist der Umrechnungsfaktor von Schritten zu realen Einheiten.<br>

**setGearFactor( M1, Z30, Z40 );** definiert für den Motor M1 ein Getriebe bestehend aus den Zahnrädern Z30 und Z40. Anschließende **setRelDistanceR**-Kommandos beziehen sich nun auf ganze Umdrehungen. **setRelDistanceR( M1, 2 );** bewegt die Achse am Ende des Getriebes um zwei Umdrehungen.<br>

Werden in **setGearFactor** ausschließlich Zahnräder angegeben, so ist die Einheit bei **setRelDistanceR** immer eine Achsumdrehung. Wurde bei **setGearFactor** auch die Spindel (WORMSCREW) verwendet, so werden bei **setRelDistanceR** Millimeter übergeben.

<hr>

Like **setRelDistance**, **setRelDistanceR** sets the motors target position. Instead of steps, this command uses real world's units.<br>

To use **setRelDistanceR**, you need to set the gear factor with **setGearFactor**, first. The factor represents the scaling between steps and real world's units.<br>

E.g., **setGearFactor( M1, Z30, Z40 );**  defines a gear conststing of Z30 and Z40. Subsequent **setRelDistanceR** commands use turns as units. **setRelDistanceR(M1, 2);** will run the axis at the end of your gear by two turns.<br>

If you only use real gears like **Z30** or **40** in **setGearFactor**, the unite of **setRelDistanceR** is always a turn. Using **WORMSREW**, the units will change to millimeters.