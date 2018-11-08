## Erstellen eines Yeelightmoduls

##Beschreibung der IoT Infrastruktur

Als kommerzielles Produkt eines Drittanbieters wird die RGBW Lampe von Yeelight [[Yee]](https://github.com/ddi2018/Smart-Home/wiki/Literatur) verwendet. Diese Glühlampe kann 16 Millionen Farben und Farbtemperaturen im Bereich von 1700K bis 6500K darstellen. Der Hersteller bietet eine Smartphone App an, mit welcher man die Lampe über WiFi steuern kann. Dazu muss die Lampe nur in einen E27 Sockel geschraubt und mit Strom versorgt werden. Zusätzlich gibt es eine gut dokumentierte Schnittstelle, die es ermöglicht auch eigene Anwendungen zur Lampensteuerung zu erstellen. Somit kann die Lampe problemlos in bestehende Projekte integriert werden. Darüber hinaus ist das Produkt mit einem Einzelpreis von etwa 15 Euro deutlich günstiger als vergleichbare Konkurrenzprodukte vonPhilips oder Osram. Die offene Schnittstelle, der günstige Preis und die WiFi Kompatibilität machen diese Lampe somit attraktiv für den Einsatz in der Infrastruktur. Nähere Information zur technischen Spezifikation dieser Beleuchtungseinheit und der Schnittstellendefinitionen finden sich auf der Herstellerseite [[Yee15]](https://github.com/ddi2018/Smart-Home/wiki/Literatur).

Da an den RGBW-Glühlampen keine Änderungen vorgenommen wurden, werden diese nicht weiter in diesem Kapitel behandelt.

## Aktor

Die Yeelight Glühlampe ist das erste kommerzielle Produkt, welches in die Infrastruktur integriert wurde. Ziel der Integration war es die Schnittstellen der Lampe vollständigkompatibel zum RGB-Controller zu gestalten. In der aktuellen Implementierung des Softwareadapters verfügt die Yeelight Beleuchtungseinheit über die selben vier Befehle wieder RGB-Controller. Eine vollständige Liste sämtlicher umsetzbarer Kommandos kann im Datenblatt des Herstellers nachgeschlagen werden [[Yee15, 9-19]](https://github.com/ddi2018/Smart-Home/wiki/Literatur). Mittels des Softwareadapters empfängt die Glühlampe die in folgender Tabelle aufgezählten Eingabeparameter über den MQTT-Kanal _sub/Aktor/Yeelight/SUFFIX_.

![Eingabeschnittstellen der RGBW-Glühlampe](https://github.com/ddi2018/Smart-Home/blob/master/Tabelle%2011.png)

Der Softwareadapter der Glühlampe akzeptiert Nachrichten mit den Kennzeichnern _data_ und _status_. Die Eingabeparameter mit dem Kennzeichner _data_ wurden bereits beschrieben. Die Ausgabeschnittstelle der Yeelight Glühlampen sind über den Kanal _pub/Aktor/Yeelight/SUFFIX_ zu erreichen. Auf Anfrage übersendet der Softwareadapter die in folgender Tabelle gelisteten Parameter.

![Ausgabeschnittstellen der RGBW-Glühlampe](https://github.com/ddi2018/Smart-Home/blob/master/Tabelle%2012.png)

Neben den bereits bekannten Parametern, erhält man zusätzlich die Information, ob die Lampe mit dem Netzwerk verbunden ist. Die Beleuchtungseinheit wird als _offline_ angezeigt, wenn diese vom Stromnetz getrennt ist. Darüber hinaus antwortet die Glühlampe mit ihrer IP-Adresse - der nativen Ein- und Ausgabeschnittstelle.

## Aktorfirmware

Da an der Firmware der Yeelight Glühlampe keine Änderungen vorgenommen werden konnten, wird auf die oben genannte Beschreibung des Softwareadapters verwiesen.