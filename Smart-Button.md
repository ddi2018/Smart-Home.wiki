# Erstellen eines Smart Buttonmoduls
## Einleitung
In folgender Abbildung ist das Hardwaremodul Smart-Button dargestellt. Im unteren Bereich der Platine ist die Baugruppe zur Spannungsversorgung zu sehen. Rechts davon erkennt man die Taster zum Auslösen des Resets und des Programmiermodus. Die Programmierschnittstelle befindet sich auf der gegenüberliegenden Seite der Platine. In der Mitte des Moduls erkennt man den markanten roten Taster.

![](https://github.com/ddi2018/Smart-Home/blob/master/Smarttaster.png "Platine des IoT Sensors Smart-Button")

Dieser rote Taster ist über GPIO10 mit dem ESP-12E Modul verbunden. In Abbildung X erkennt man, wie der Taster verschaltet ist. Mittels des 10 kW Pull-Down Widerstandes R2 wird GPIO10, solange der Taster nicht betätigt wird, mit Masse verbunden. Drückt man nun Taster S3, so liegt am Pin 3.3 V an und das Modul registriert einen Klick.

![](https://github.com/ddi2018/Smart-Home/blob/master/Smarttaster%20Schaltkreis.png "Schaltplanausschnitt Smart-Button")

## Schnittstelle
Der Mikrocontroller ist mit dem großen Taster, welcher sich mittig auf der Platine befin-det, in der Lage, vier unterschiedliche Klickmuster zu erkennen.Die Eingabeparameter werden mittels des Kanals _sub/Sensor/Smart-Button/SUFFIX_ empfangen und sind in der Tabelle aufgelistet. Das Suffix ist eine ganze Zahl, richtet sich nach der Anzahl von Smart-Button Modulen im Netzwerk und wird vom Namensvergabedienst verwaltet und zugewiesen.

![Eingabeschnittstellen des Sensors Smart-Button](https://github.com/ddi2018/Smart-Home/blob/master/Tabelle1.png)

Nachrichten, die die Kennzeichnername,configoderstautsenthalten, werden akzeptiert. Falls der Kennzeichnernamegefunden wird, prüft die Software, ob die Parameter _new_name_ und _suffix_ vorhanden sind. Beide Eingabewerte werden als String erwartet.Der Nutzer selbst benötigt diese Eingabeschnittstelle nicht, da diese ausschließlich zurKommunikation zwischen den Maschinen gilt.Nutzdaten, die mit dem Kennzeichnerconfigmarkiert sind, können die Parameterset_ticks,set_pressTicksundresetClicksenthalten.set_ticksist eine ganze Zahl zwischen 1 und 1000 und gibt die zu verstreichende Zeit in Millisekunden an, bis ein einfacher Klickregistriert wird. Tätigt der Nutzer in dieser Zeit einen zweiten Klick, so kann das Mo-dul einen Doppelklick registrieren. Der Parameterset_pressTicksist ganzzahlig von 1 bis 2000 definiert und gibt die Zeit in Millisekunden an, bis ein langes Drücken des Tasters erkannt wird. _resetClick_ setzt einen internen Zähler, welcher die Anzahl der insgesamt getätigten Klicks dokumentiert, auf 0 zurück. Um beispielsweise die Zeit, bis ein einfacher Klick registriert wird, auf 500 ms herunter zusetzen und dabei noch den Klickzähler neuzu starten, müsste folgende Nutzdaten versendet werden:

`{`
`"identifier":"name",`
`"set_ticks":500,"`
`resetClicks":1`
`}`

Der Kennzeichnerstatusbenötigt keine zusätzlichen Parameter. Die Funktionalität wurde bereits erläutert. Die Ausgabeparameter werden mittels des _Kanalspub/Sensor/Smart-Button/SUFFIX_ versenden und sind in folgender Tabelle aufgelistet.

![Ausgabeschnittstellen des Sensors Smart-Button](https://github.com/ddi2018/Smart-Home/blob/master/Tabelle2.png)

Nachrichten, die die Kennzeichnername,_config_ oder _stauts_ enthalten, werden akzeptiert. Falls der Kennzeichnernamegefunden wird, prüft die Software, ob die Parameter _new_name_ und _suffix_ vorhanden sind. Beide Eingabewerte werden als String erwartet. Der Nutzer selbst benötigt diese Eingabeschnittstelle nicht, da diese ausschließlich zur Kommunikation zwischen den Maschinen gilt. Nutzdaten, die mit dem Kennzeichner _config_ markiert sind, können die Parameter _set_ticks_, _set_pressTicks_ und _resetClicks_ enthalten. _set_ticks_ ist eine ganze Zahl zwischen 1 und 1000 und gibt die zu verstreichende Zeit in Millisekunden an, bis ein einfacher Klickregistriert wird. Tätigt der Nutzer in dieser Zeit einen zweiten Klick, so kann das Modul einen Doppelklick registrieren. Der Parameter _set_pressTicks_ ist ganzzahlig von 1 bis 2000 definiert und gibt die Zeit in Millisekunden an, bis ein langes Drücken des Tasters erkannt wird. _resetClick_ setzt einen internen Zähler, welcher die Anzahl der insgesamt ge-tätigten Klicks dokumentiert, auf 0 zurück. Um beispielsweise die Zeit, bis ein einfacher