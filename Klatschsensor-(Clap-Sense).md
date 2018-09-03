## Erstellen eines smarten Klatschsensormoduls Clap Sense
Dieses Internet of Things Gerät ist mit Hilfe des Mikrofonmoduls KY-037 [[Jil16]](https://github.com/ddi2018/Smart-Home/wiki/Literatur), welches in Abbildung X dargestellt ist, in der Lage Umgebungsgeräusche wahrzunehmen.Im Szenario wird diese Komponente zur Erkennung von einem doppelten Klatschen ver-wendet, wobei natürlich auch andere Anwendungsfälle denkbar sind.

![](https://github.com/ddi2018/Smart-Home/blob/master/Mikrofonmodul.png "Mikrofonmodul KY-037")

Das Mikrofonmodul besteht u.a. aus einem Mikrofon, einem Operationsverstärker und einem Trimmpotentiometer. Über den Ausgang A0 können die durch die Geräusche erzeugten Spannungen auslesen werden. Zusätzlich ist es möglich über den Trimmer einen Schwellwert einzustellen. Sobald dieser Überschritten wird, ist am Ausgang D0 eine logische 1 messbar. Die beschriebene Schaltung versorgt den Sensor mit einer Spannung von 3.3 V. Der digitale Ausgang D0 ist mit dem GPIO10 des ESP-12E Moduls verbunden. Darüber hinaus wurde eine Verbindung zwischen dem Ausgang A0 und dem analogen Eingang des Mikrocontrollers aufgebaut. Die gesamte Platine ist folgender Abbilung dargestellt. 

![](https://github.com/ddi2018/Smart-Home/blob/master/clap.png "Platine des IoT Sensors Clap Sense")

Um Nachrichten zu empfangen, abonniert der Klatsch-Sensor den MQTT-Kanal _sub/Sen-sor/Klatsch/SUFFIX_. Das Suffix wird vom Namensvergabedienst verwaltet und zugewiesen. Die Eingabeparameter sind in der folgenden Tabelle aufgezählt.

![](https://github.com/ddi2018/Smart-Home/blob/master/Tabelle3.png "Eingabeschnittstellen des Klatsch-Sensor")

Nachrichten, die mit Kennzeichner _name_, _config_ und _status_ enthalten, werden vom Klatsch-Sensor akzeptiert. Da die Funktionalität von _config_ und _name_ bereits beschrieben wurde, wird nicht erneut auf diese eingegangen. Als Konfigurationsparameter erwartet der Klatschsensor die Parameter _set_pwr_, welcher es ermöglicht das Modul zu de- und aktivieren. Die Ausgabeparameter werden mittels des Kanal _spub/Sensor/Klatsch/SUFFIX_ versenden und sind in folgender Tabelle aufgelistet:

![](https://github.com/ddi2018/Smart-Home/blob/master/Tabelle4.png "Ausgabeschnittstellen des Klatsch-Sensor")

Wenn der Sensor zwei kurze, laute und zeitlich dicht hintereinander gefolgte Geräusche wahrnimmt und der Parameter _pwr_ auf _on_ gesetzt ist, so versendet das Modul folgendeNachricht:

`{` `"identifier": "data",` `"clapDetected": true` `}`

Als Statusmeldung versendet _Clap-Sense_ den _pwr_ Zustand und die Anzahl der zuvor gemeldeten Klatschlaute.

## Sensorfirmware
