<table>
<tr valign="middle">
<td align="center"><img src="https://github.com/elektrofuzzis/ftPwrDrive/blob/master/wikifiles/img/arduino/arduino.png"></td>
<td align="center"><img src="https://github.com/elektrofuzzis/ftPwrDrive/blob/master/wikifiles/img/arduino/ftduino.png"></td>
<td align="center"><img src="https://github.com/elektrofuzzis/ftPwrDrive/blob/master/wikifiles/img/python/python.png"></td>
<td align="center"><img src="https://github.com/elektrofuzzis/ftPwrDrive/blob/master/wikifiles/img/ROBOPro/robopro.png"</td>
</tr>
<tr>
<td colspan="2"><img src="https://github.com/elektrofuzzis/ftPwrDrive/blob/master/wikifiles/img/arduino/setAbsDistanceR.png"></td>
<td><img src="https://github.com/elektrofuzzis/ftPwrDrive/blob/master/wikifiles/img/python/setAbsDistanceR.png"></td>
<td><img src="https://github.com/elektrofuzzis/ftPwrDrive/blob/master/wikifiles/img/ROBOPro/setAbsDistanceR.png"></td>
</tr>
</table>

Mit **setAbsDistanceR** wird ähnlich wie bei **setAbsDistance** ein Verfahrziel in absoluten Koordianten vorgegeben. Während bei **setAbsDistance** die Koordinaten in Schritten angegeben werden, nutzt **setAbsDistanceR** echte Einheiten.
<br>


Um **setAbsDistanceR** zu nutzen, muss zunächst mit **setGearFactor** der Getriebefaktor festgelegt werden. Der Getriebefaktor ist der Umrechnungsfaktor von Schritten zu realen Einheiten.<br>

**setGearFactor( M1, Z30, Z40 );** definiert für den Motor M1 ein Getriebe bestehend aus den Zahnrädern Z30 und Z40. Anschließende **setAbsDistanceR**-Kommandos beziehen sich nun auf ganze Umdrehungen. **setAbsDistanceR( M1, 2 );** bewegt den Motor so, dass die Achse am Ende des Getriebes zwei Umdrehungen von Nullpunkt entfernt zu Stillstand kommt.<br>

Werden in **setGearFactor** ausschließlich Zahnräder angegeben, so ist die Einheit bei **setAbsDistanceR** immer eine Achsumdrehung. Wurde bei **setGearFactor** auch die Spindel (WORMSCREW) verwendet, so werden bei **setAbsDistanceR** Millimeter übergeben.

<hr>

Like **setAbsDistance**, **setAbsDistanceR** sets the motors target position. Instead of steps, this command uses real world's units.<br>

To use **setAbsDistanceR**, you need to set the gear factor with **setGearFactor**, first. The factor represents the scaling between steps and real world's units.<br>

E.g., **setGearFactor( M1, Z30, Z40 );**  defines a gear conststing of Z30 and Z40. Subsequent **setAbsDistanceR** commands use turns as units. **setAbsDistanceR(M1, 2);** will run the motor until a two turns distance from the origin.<br>

If you only use real gears like **Z30** or **40** in **setGearFactor**, the unite of **setAbsDistanceR** is always a turn. Using **WORMSREW**, the units will change to millimeters.