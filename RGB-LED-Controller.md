## RGB-Controller
Der RGB Controller ist in der Lage einen RGB-LED Streifen zu steuern. Die drei Farbkanäle sind folgendermaßen am ESP-12E Modul angeschlossen: Der rote Farbkanal ist mit _GPIO12_, der grüne mit _GPIO14_ und der blaue mit _GPIO13_ verbunden. _VCC_ des LED-Streifens ist direkt an der 12 V Spannungsversorgung angeschlossen. Um rotes Licht aufleuchten zu lassen, wird _GPIO12_ auf _low_ geschaltet. Da wie zuvor beschrieben sämtliche Pins nur 3.3 V tolerant sind, würde dieser Vorgang den Mikrocontroller zerstören. Aus diesem Grund wird MOSFET Transistor _IRLZ34N_ [Rec97] verwendet, welcher sich durch schnelle Schaltvorgänge auszeichnet. Diese sind notwendig, da die Farben auf dem LED-Streifen durch Pulsweitenmodulation erzeugt werden.


![](https://github.com/ddi2018/Smart-Home/blob/master/RGB%20Schaltplan.png "Schaltplan der Farbsteuerung")

In der vorherigen Abbildung ist der Schaltplan, welcher die Realisierung der Farbkanalsteuerung darstellt, erkennbar. _Gate_ ist jeweils mit dem _GPIO_ verbunden. Sobald an diesem Eingang eine positive Spannung anliegt, schaltet der Transistor _Drain_, also den Farbkanal, und _Source_, in diesem Fall Masse, zusammen. Dadurch schließt sich der Stromkreis undder jeweilige Farbkanal leuchtet im Streifen auf. Um ungewollte Schaltvorgänge zu vermeiden, sind die Eingänge der _Gates_ jeweils über einen _Pull-Down_ Widerstand mit Masse verbunden. Die vollständige Platine ist in folgender Abbildung dargestellt.

![](https://github.com/ddi2018/Smart-Home/blob/master/RGB.png "Platine des IoT Aktors RGB-Controller")

## Schnittstellen
Das Modul RGB-Controller abonniert den MQTT-Kanal _sub/Aktor/RGB-LED/SUFFIX_ um Nachrichten aus dem Netzwerk zu erhalten. Mit der aktuellen Firmware ist der Aktor in der Lage vier unterschiedliche Befehle auszuführen, welche in der folgenden Tabelle aufgeführt sind.

![](https://github.com/ddi2018/Smart-Home/blob/master/Tabelle9.png "Eingabeschnittstellen des RGB-Controllers")

Mittels des Parameters _set_pwr_ kann die LED Leiste an und ausgeschaltet werden; der Mikrocontroller selbst ist davon nicht betroffen. In der Schnittstellendefinition der Yeelight Glühlampe ist vermerkt, dass eingehende Befehle zum Setzen der Farbe und der Helligkeit verworfen werden, falls die Glühlampe ausgeschaltet ist [Yee15, 11 ff.]. Da das System im Hinblick auf die Schnittstellen möglichst konsistent ist, werden Befehle zum Setzen der Farbe und der Helligkeit ebenfalls verworfen, falls der LED Streifenausgeschaltet ist.
 
Aufgrund von Anwendungsfällen, in denen es lästig wäre die Leiste manuell an und aus zuschalten, wurde zusätzlich der Parameter _toggle_ eingefügt. Empfängt das Modul diesenBefehl, so wird der aktuelle Zustand des LED Streifens umgeschaltet. Wenn das Licht aus war, wird es angeschaltet und umgekehrt. Dies ist besonders bei der Implementierung eines Kippschalters hilfreich. 

Das Modul ist in der Lage 16.581.375 Farben darzustellen. Um einen Farbwert zu setzen, muss ein Feld (array), welches aus drei ganzen Zahlen zwischen 0 und 255 besteht, empfangen werden. Die Farben ergeben sich dann aus dem RGB-Farbmodell, bei welchem die erste Zahl den Rotanteil, die zweite den Grünanteil und die dritte Zahl den Blauanteil darstellt. Um beispielsweise die Farbe Rot darzustellen, muss folgender Befehl an den Mikrocontroller gesendet werden:

`{` `"identifier":"data",` `"set_rgb":[255,0,0]` `}`

Außerdem kann der RGB-Controller die Helligkeit in ganzzahligen Prozenten dimmen, wobei bei 0 % die Leiste aus ist und bei 100 % die LED in voller Helligkeit leuchtet.
Der Farbton bleibt während des Dimmvorgangs erhalten. Möchte man beispielsweise die grüne Farbe anzeigen lassen, jedoch nur mit 50 % Helligkeit, so kann man auch beide Parameter miteinander kombinieren. Die Reihenfolge in der JSON Nachricht ist dabeinicht relevant. Es wird immer zuerst der Farbwert gesetzt und im Anschluss die Helligkeit gedimmt.

`{` `"identifier":"data",` `"set_brightness":50,` `"set_rgb":[0,255,0]` `}`

Die Ausgabeschnittstelle ist über dem MQTT-Kanal _pub/Aktor/RGB-LED/SUFFIX_ erreichbar. Wird der Aktor aufgefordert einen Statusbericht zu erfassen, so teilt dieser dannmit, ob die LED-Leiste angeschaltet ist, und welche Farb- bzw. Helligkeitswerte als letztesgesetzt wurden. Die Zusammenfassung der Parameter ist der folgenden Tabelle zu entnehmen.

![](https://github.com/ddi2018/Smart-Home/blob/master/Tabelle10.png "Ausgabeschnittstellen des RGB-Controllers")