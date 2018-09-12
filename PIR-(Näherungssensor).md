## Einleitung

Dieser Internet of Things Gerät verwendet denPIRSensormodul HC-SR501 [[HAO]](https://github.com/ddi2018/Smart-Home/wiki/Literatur). Der PIR Sensor oder auch passiver Infrarotsensor genannt, muss im Gegensatz zu anderenpräsenzerkennenden Sensoren keinen Ultraschall oder eigene Infrarotstrahlung versendenum Bewegungen zu erkennen. Stattdessen detektiert dieser Sensor die Hohlraumstrahlung von Objekten, welche bei der Körpertemperatur eines Menschens eine Wellenlänge von 10 μm besitzt [[PJ16, 25 ff.]](https://github.com/ddi2018/Smart-Home/wiki/Literatur).

In der Abbildung ist das Modul mit Sensor abgebildet. Man erkennt den PIR auf welcher sich eine fresnelsche Stufenlinse zur Bündelung der Infrarotstrahlen befindet. DasSensormodul benötigt eine Eingangspannung zwischen 5 V und 20 V. Die Versorgungsspannung erhält dieses Modul daher direkt aus dem 12 V Netzteil. Darüber hinaus verfügtder Detektor über einen digitalen Ausgang. Dieser liefert 3,3 V, falls sich ein Objekt ineinem Bereich von 7 m und 120° dem Sensor nährt. Wie auch bei den Modulen zuvor, ist dieser Pin mit _GPIO10_ verbunden. 

![](https://github.com/ddi2018/Smart-Home/blob/master/PIR.png "Platine des IoT Sensors PIR")

## Schnittstelle

Die Eingabeparameter werden mittels des Kanals _sub/Sensor/PIR/SUFFIX_ empfangenund sind in der folgenden Tabelle aufgelistet. Das Suffix wird vom Namensvergabedienst zugewiesen und verwaltet.

![](https://github.com/ddi2018/Smart-Home/blob/master/Tabelle5.png "Eingabeschnittstellen des PIR Sensors")

Nachrichten, die mit Kennzeichnername, _config_ und _status_ enthalten, werden vom Sensor akzeptiert. Da die Funktionalität von _config_ und name bereits beschrieben wurde, wird nicht erneut auf diese eingegangen. Als Konfigurationsparameter erwartetdas PIR-Modul die Parameter _set_pwr_ und _set_debounceTime_. Mittels _set_pwr_ kann manfestlegen, ob das Modul erkannte Bewegungen melden soll. Mit Hilfe des Parameters _set_debounceTime_ kann man ein Zeitintervall zwischen einer und 1024 Sekunden setzen. Sollte der Sensor eine Bewegung feststellen, so kann erst nach Ablauf dieser Zeit eineweiterer Alarm gemeldet werden. Ein beispielhafter Konfigurationsbefehl, der den Sensor aktiviert und die Sperrzeit auf 60 Sekunden setzt, ist Folgender:

`{` `"identifier": "config",` `"set_pwr": "on",` `"set_debounceTime": 60,` `}`

Ausgabeparameter werden mittels des Kanals _pub/Sensor/PIR/SUFFIX_ versendet und sind in der folgenden Tabelle aufgelistet:

![](https://github.com/ddi2018/Smart-Home/blob/master/Tabelle6.png "Ausgabeschnittstellen des PIR Sensors")

Sobald der Sensor eine Bewegung feststellt, sich nicht in der Wartezeit _debounce_time_ befindet und der Sensormodus aufongestellt ist, wird eine Nachricht mit der Kennung _data_ und dem Paratmeter _motionDetected_ versendet. Eine Statusmeldung enthält drei Parameter. Zunächst gibt es _pwr_, welcher angibt, ob sich das Modul im Alarmmodus befindet. Der Parameter _debounceTime_ gibt die aktuell konfigurierte Wartezeit zwischen dem Versenden von Nachrichten an. Der letzte Wert _alarms_ zählt die Anzahl der gemeldeten Bewegungen. Hat das PIR Modul beispielsweise 912 Alarme gemeldet und befindet sich nicht im Alarmmodus, sieht der Statusbericht folgendermaßen aus:

`{` `"identifier": "status",` `"pwr": "off",` `"debounceTime": 60,` `"alarms": 912` `}`

## Sensorfirmware

Der Aufbau der internen Variablen des PIR erinnert an die des Moduls Clap-Sense. Auchhier gibt es zwei Modi und eine gewisse Zeitsperre, die verhindern soll, dass der Sensor nicht zu oft Bewegungen detektiert. Standardmäßig liegt diese Zeitsperre bei 10 Sekunden. Die Sperre kann jedoch mit Hilfe von _config_ Daten, wie beschrieben, geändert werden. Zudem gibt es Zeitstempel und ebenfalls einen Zähler, umdie Anzahl der ausgelösten Alarme festzustellen. 

Der Programmablauf wird folgendermaßen durchgeführt: Zunächst wird geprüft, ob am angeschlossenen Pin eine logische 1 anliegt. Im Anschluss werden zwei Zeitstempel verglichen um festzustellen, ob seit dem letzten Auslösen bereits zehn Sekunden vergangen sind. Ist zusätzlich noch der Alarmmodus aktiviert, sendet das Modul die in Kapitelabschnitt definierten Nutzdaten an den MQTT-Broker und inkrementiert die Anzahl der gesendeten Alarme um eins. Falls dieser Sensor mit der serielle Schnittstelle verbunden ist, erhält man zusätzlich noch eine Empfangsbestätigung. 

Anwendungsfälle sind die Entwicklung einer Alarmanlage, die zusätzlich auch die Uhrzeit an dem der Bewegungsmelder ausgelöst wurde, aufzeichnet, oder ein Nachtlicht, welches beispielsweise mit der Wetterstation gekoppelt werden könnte. Der gemessene Wert des Fotowiderstandes signalisiert dem Aktor, dass es nun dunkel genug für die Verwendung des Nachtlichts ist.