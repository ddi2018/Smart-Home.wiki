## Einleitung

Dieser Internet of Things Gerät verwendet denPIRSensormodul HC-SR501 [HAO]. Der PIR Sensor oder auch passiver Infrarotsensor genannt, muss im Gegensatz zu anderenpräsenzerkennenden Sensoren keinen Ultraschall oder eigene Infrarotstrahlung versendenum Bewegungen zu erkennen. Stattdessen detektiert dieser Sensor die Hohlraumstrahlung von Objekten, welche bei der Körpertemperatur eines Menschens eine Wellenlänge von 10 μm besitzt [PJ16, 25 ff.].

In der Abbildung ist das Modul mit Sensor abgebildet. Man erkennt den PIR auf welcher sich eine fresnelsche Stufenlinse zur Bündelung der Infrarotstrahlen befindet. DasSensormodul benötigt eine Eingangspannung zwischen 5 V und 20 V. Die Versorgungsspannung erhält dieses Modul daher direkt aus dem 12 V Netzteil. Darüber hinaus verfügtder Detektor über einen digitalen Ausgang. Dieser liefert 3,3 V, falls sich ein Objekt ineinem Bereich von 7 m und 120° dem Sensor nährt. Wie auch bei den Modulen zuvor, ist dieser Pin mit _GPIO10_ verbunden. 

![](https://github.com/ddi2018/Smart-Home/blob/master/PIR.png "Platine des IoT Sensors PIR")

## Schnittstelle

Die Eingabeparameter werden mittels des Kanals _sub/Sensor/PIR/SUFFIX_ empfangenund sind in der folgenden Tabelle aufgelistet. Das Suffix wird vom Namensvergabedienst zugewiesen und verwaltet.

