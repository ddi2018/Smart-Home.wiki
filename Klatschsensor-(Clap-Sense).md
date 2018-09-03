## Erstellen eines smarten Klatschsensormoduls Clap Sense
## Einleitung
Dieses Internet of Things Gerät ist mit Hilfe des Mikrofonmoduls KY-037 [[Jil16]](https://github.com/ddi2018/Smart-Home/wiki/Literatur), welches in Abbildung X dargestellt ist, in der Lage Umgebungsgeräusche wahrzunehmen.Im Szenario wird diese Komponente zur Erkennung von einem doppelten Klatschen ver-wendet, wobei natürlich auch andere Anwendungsfälle denkbar sind.

![](https://github.com/ddi2018/Smart-Home/blob/master/Mikrofonmodul.png "Mikrofonmodul KY-037")

Das Mikrofonmodul besteht u.a. aus einem Mikrofon, einem Operationsverstärker und einem Trimmpotentiometer. Über den Ausgang A0 können die durch die Geräusche erzeugten Spannungen auslesen werden. Zusätzlich ist es möglich über den Trimmer einen Schwellwert einzustellen. Sobald dieser Überschritten wird, ist am Ausgang D0 eine logische 1 messbar. Die beschriebene Schaltung versorgt den Sensor mit einer Spannung von 3.3 V. Der digitale Ausgang D0 ist mit dem GPIO10 des ESP-12E Moduls verbunden. Darüber hinaus wurde eine Verbindung zwischen dem Ausgang A0 und dem analogen Eingang des Mikrocontrollers aufgebaut. Die gesamte Platine ist folgender Abbilung dargestellt. 

![](https://github.com/ddi2018/Smart-Home/blob/master/clap.png "Platine des IoT Sensors Clap Sense")

## Schnittstelle
Um Nachrichten zu empfangen, abonniert der Klatsch-Sensor den MQTT-Kanal _sub/Sen-sor/Klatsch/SUFFIX_. Das Suffix wird vom Namensvergabedienst verwaltet und zugewiesen. Die Eingabeparameter sind in der folgenden Tabelle aufgezählt.

![](https://github.com/ddi2018/Smart-Home/blob/master/Tabelle3.png "Eingabeschnittstellen des Klatsch-Sensor")

Nachrichten, die mit Kennzeichner _name_, _config_ und _status_ enthalten, werden vom Klatsch-Sensor akzeptiert. Da die Funktionalität von _config_ und _name_ bereits beschrieben wurde, wird nicht erneut auf diese eingegangen. Als Konfigurationsparameter erwartet der Klatschsensor die Parameter _set_pwr_, welcher es ermöglicht das Modul zu de- und aktivieren. Die Ausgabeparameter werden mittels des Kanal _spub/Sensor/Klatsch/SUFFIX_ versenden und sind in folgender Tabelle aufgelistet:

![](https://github.com/ddi2018/Smart-Home/blob/master/Tabelle4.png "Ausgabeschnittstellen des Klatsch-Sensor")

Wenn der Sensor zwei kurze, laute und zeitlich dicht hintereinander gefolgte Geräusche wahrnimmt und der Parameter _pwr_ auf _on_ gesetzt ist, so versendet das Modul folgendeNachricht:

`{` `"identifier": "data",` `"clapDetected": true` `}`

Als Statusmeldung versendet _Clap-Sense_ den _pwr_ Zustand und die Anzahl der zuvor gemeldeten Klatschlaute.

## Sensorfirmware

Die Firmware dieses Moduls unterstützt zwei Modi; nämlich _Alarm: ON_ und _Alarm: OFF_. Zusätzlich gibt es wie beim Smart-Button einen Zähler, welcher in diesem Fall die Anzahl der registrierter Klatschlaute zählt, und diverse Zeitstempel, die aufgrund einerunten erläuterten Schwäche des Sensors notwendig waren. Das Mikrofon reagiert im Zusammenspiel mit dem Operationsverstärker sehr sensibel, sodass ein lautes Geräusch den Sensor gleich mehrmals hintereinander auslösen kann. Dieses Phänomen nennt man auch prellen. Es ist zwar möglich dieses Problem seitens der Hardware zu beseitigen, indem man den Schwellenwert mittels des Trimmers umstellt, jedoch hat dies zur Folge, dass das Klatschen sehr laut und unnatürlich klingen muss, da-mit der Sensor überhaupt auslöst. Dieses Problem wurde seitens der Software mit Einsatzmehrerer Zeitstempel, wie unten beschrieben, gelöst.

Regelmäßig wird die Spannung an _GPIO10_ überprüft und im Falle eines Auslösens des Sensors wird ein erster Zeitstempel gesetzt. Mit diesem wird überprüft, ob bereits vor 250 ms schon einmal der Schwellenwert überschritten wurde. Falls ja, kann man davonausgehen, dass es sich um ein Prellen handelt und diese Information verwerfen. Andernfalls wird eine interne Variable inkrementiert und die _if_ Abfrage via _return_ Anweisung vorzeitig verlassen. Da die interne Variable nun auf 1 steht, wird geprüft, ob binnen dernächsten Sekunde ein weiteres Signal vorliegt. Falls nicht, kann kein doppeltes Klatschen mehr vorliegen und die Variable wird wieder auf 0 gesetzt. Sollte jedoch in dem Zeitraumvon 250 ms bis 1000 ms nach dem ersten Signal ein Weiteres vorliegen, wird eine, wie zuvor definierte, Nachricht an der MQTT-Broker versendet. Typische Anwendungsfälle wären entweder das klassische Klatschlicht oder mit kleineren Anpassungen der Firmware das Realisieren einer Alarmanlage. Denkbar wäre auchein Projekt um festzustellen, wann es in meiner Abwesenheit an der Tür geklingelt oder geklopft hat.