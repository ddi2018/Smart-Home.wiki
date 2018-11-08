# Erstellen einer Sonoff Basic Station

## Beschreibung der IoT Infrastruktur

Das WiFi kompatible Relais Sonoff Basic von ITEAD [IISC] wird als weiteres kommerzielles Produkt innerhalb der Infrastruktur als schaltbare Steckdose eingesetzt. Wie auch beider Yeelight Glühlampe bietet der Hersteller eine App zur Steuerung des Schalters an. Im Gegensatz zur Yeelight, befindet sich auf der Platine der Mikrocontroller ESP8266EX und darüber hinaus eine mit serielle Schnittstelle. Dies ermöglicht es den Schalter mit selbst geschriebener Firmware auszustatten. Somit ist auch dieses Produkt unabhängig von der Hersteller-App nutzbar und auch ohne Softwareadapter in die Infrastruktur integrierbar. Es lässt sich ein Haushaltsgegenstand, welcher mit Energie aus der Steckdose versorgt wird, an- und ausschalten. Auch bei diesem Produkt ist der günstige Preis in Höhe von 5 Euro ebenfalls ein gutes Argument den Schalter für die Umsetzung der Aufgabenstellung zu übernehmen.

## Entwicklung der IoT Hardwaremodule
Die Platine des Moduls Sonoff Basic wurde einmalig aus dem Gehäuse entfernt und mit eigener Firmware ausgestattet. Die verwendete Anleitung ist unter folgender URL zu finden [wik17]. Um den Sonoff Basic Schalter als _smarte_ Steckdose zu verwenden, wird ein Kabel benötigt, welches eine Steckdose mit dem Eingang der Platine verbindet. Ein weiteres Kabelverbindet den Platinenausgang mit einem Steckdosensockel. Insgesamt erinnert der Aufbau an ein gewöhnliches Verlängerungskabel. Aktoren, wie beispielsweise ein Ventilator oder eine Lampe, können nun mit der schaltbaren Steckdose verbunden werden. Um das Modul abzusichern, wird der Schalter in einem Plastikgehäuse befestigt und die herausgeführten Kabel zusätzlich mit Spannklemmen fixiert. Dies verhindert das Herausziehen der Kabel aus dem Gehäuse. Darüber hinaus sind die Schutzleiter oberhalb des Schalters miteinander verbunden, da das Modul selbst keine Leiterbahn dafür vorsieht. So wird sichergestellt, dass der FI-Schalter die Stromverbindung im Falle eines Unfalls rechtzeitig trennen kann. Somit ist der Aufbau und die Beschreibung der verwendeten Hardware, welche als Things in der Infrastruktur verwendet werden, abgeschlossen. Folgend wird erläutert, wie die IoT Geräte innerhalb der Infrastruktur kommunizieren.

## Kommunikationsarchitektur und Schnittstellen
Das Modul Sonoff Basic erfüllt innerhalb der Infrastruktur die Aufgabe einer schaltbaren Steckdose. Die Firmware der Steckdose abonniert den Kanal _sub/Aktor/Steckdose/SUFFIX_ und kann mittels der in folgender Tabelle aufgeführten Parameter an und ausgeschaltet werden. Wenn die Steckdose ausgeschaltet ist, so wird das Gerät, welches mit dieser verbunden ist, nicht mehr mit Energie versorgt und schaltet sich folglich ebenfalls aus.

![Eingabeschnittstellen der Steckdose](https://github.com/ddi2018/Smart-Home/blob/master/Tabelle%2013.png)

Der Ausgabeparameter der Steckdose ist über den Kanal _pub/Aktor/Steckdose/SUFFIX_ empfangbar. Die Definition der Ausgabeschnittstelle ist in der folgenden Tabelle dargestellt.

![Ausgabeschnittstellen der Steckdose](https://github.com/ddi2018/Smart-Home/blob/master/Tabelle%2014.png)

Die Statusmeldung enthält die Information, ob der Zustand der Steckdose gerade an oder aus ist. Dies ist sinnvoll, um auch außerhalb eines Raumes feststellen zu können, ob die an der Steckdose beispielsweise eine angeschlossene Stehlampe mit Strom versorgt wird oder nicht. Damit ist die Schnittstellendefinition der verwendeten Hardwaremodule vollständig. 