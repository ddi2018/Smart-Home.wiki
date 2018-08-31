# Erstellen eines Smart Buttonmoduls
## Einleitung
In folgender Abbildung ist das Hardwaremodul Smart-Button dargestellt. Im unteren Bereich der Platine ist die Baugruppe zur Spannungsversorgung zu sehen. Rechts davon erkennt man die Taster zum Auslösen des Resets und des Programmiermodus. Die Programmierschnittstelle befindet sich auf der gegenüberliegenden Seite der Platine. In der Mitte des Moduls erkennt man den markanten roten Taster.

![](https://github.com/ddi2018/Smart-Home/blob/master/Smarttaster.png "Platine des IoT Sensors Smart-Button")

Dieser rote Taster ist über GPIO10 mit dem ESP-12E Modul verbunden. In Abbildung X erkennt man, wie der Taster verschaltet ist. Mittels des 10 kW Pull-Down Widerstandes R2 wird GPIO10, solange der Taster nicht betätigt wird, mit Masse verbunden. Drückt man nun Taster S3, so liegt am Pin 3.3 V an und das Modul registriert einen Klick.

![](https://github.com/ddi2018/Smart-Home/blob/master/Smarttaster%20Schaltkreis.png "Schaltplanausschnitt Smart-Button")

## Schnittstelle
Der Mikrocontroller ist mit dem großen Taster, welcher sich mittig auf der Platine befin-det, in der Lage, vier unterschiedliche Klickmuster zu erkennen.Die Eingabeparameter werden mittels des Kanals _sub/Sensor/Smart-Button/SUFFIX_ empfangen und sind in der Tabelle aufgelistet. Das Suffix ist eine ganze Zahl, richtet sich nach der Anzahl von Smart-Button Modulen im Netzwerk und wird vom Namensvergabedienst verwaltet und zugewiesen.

![Eingabeschnittstellen des Sensors Smart-Button](https://github.com/ddi2018/Smart-Home/blob/master/Tabelle1.png "Eingabeschnittstellen des Sensors Smart-Button")

Nachrichten, die die Kennzeichnername,configoderstautsenthalten, werden akzeptiert. Falls der Kennzeichnernamegefunden wird, prüft die Software, ob die Parameter _new_name_ und _suffix_ vorhanden sind. Beide Eingabewerte werden als String erwartet.Der Nutzer selbst benötigt diese Eingabeschnittstelle nicht, da diese ausschließlich zur Kommunikation zwischen den Maschinen gilt.

Nutzdaten, die mit dem Kennzeichnerconfigmarkiert sind, können die Parameter _set_ticks_ , _set_pressTicks_ und _resetClicks_ enthalten. _set_ticks_ ist eine ganze Zahl zwischen 1 und 1000 und gibt die zu verstreichende Zeit in Millisekunden an, bis ein einfacher Klickregistriert wird. Tätigt der Nutzer in dieser Zeit einen zweiten Klick, so kann das Modul einen Doppelklick registrieren. Der Parameter _set_pressTicks_ ist ganzzahlig von 1 bis 2000 definiert und gibt die Zeit in Millisekunden an, bis ein langes Drücken des Tasters erkannt wird. 

_resetClick_ setzt einen internen Zähler, welcher die Anzahl der insgesamt getätigten Klicks dokumentiert, auf 0 zurück. Um beispielsweise die Zeit, bis ein einfacher Klick registriert wird, auf 500 ms herunter zusetzen und dabei noch den Klickzähler neuzu starten, müsste folgende Nutzdaten versendet werden:

`{`
`"identifier":"name",`
`"set_ticks":500,"`
`resetClicks":1`
`}`

Der Kennzeichnerstatusbenötigt keine zusätzlichen Parameter. Die Funktionalität wurde bereits erläutert. Die Ausgabeparameter werden mittels des _Kanalspub/Sensor/Smart-Button/SUFFIX_ versenden und sind in folgender Tabelle aufgelistet.

![Ausgabeschnittstellen des Sensors Smart-Button](https://github.com/ddi2018/Smart-Home/blob/master/Tabelle2.png "Ausgabeschnittstellen des Sensors Smart-Button")

Zum Versenden werden die Kennzeichnerdataundstatusverwendet. Wie zuvor erläutertkann das Modul vier Klickmuster unterscheiden. Es ist möglich einen einfachen Klick, zwei schnell aufeinander folgende Klicke, ein langes Drücken und das Loslassen deslangen Drückens des Taster zu erkennen. Diese Informationen werden mit dem _ParameterclickEvent_ zusammenfasst. Tätigt der Nutzer exemplarisch einen Doppelklick, so wirdfolgende Nachricht versendet:

`{`
`"identifier":"data",`
`"clickEvent":"onDoubleClick"`
`}`

Ein Statusbericht enthält Informationen über die Stellwerte der zuvor dargestellten Parameter _ticks_ und _pressTicks_. Der Parameter _totalClicks_ ist eine ganze Zahl und gibt an, wie oft der Taster seit des letzten Neustarts des Moduls betätigt wurde. Ein exemplarischer Statusbericht sieht folgendermaßen aus:

`{`
`"identifier":"status",`
`"ticks":500,`
`"pressTicks":1000,`
`"clickEvent":80085}`
`}`
## Sensorfirmware

Wie in der Tabelle bereits dargestellt, verfügt dieser Sensor über die internen Parameter _ticks_, _pressTicks_ und _totalClickCount_. Empirische Untersuchen haben ergeben, dass ein Wert von 600 ms ein guter Kompromiss zwischen Latenz nach dem Betätigen eines einzigen Klicks und der Zeit, um einen Doppelklick auszulösen ist. Wählt man den Parametervontickszu groß, so wartet der Knopf zu lange auf einen zweiten Klick und es fühlt sich so an, als wäre die Übertragung zwischen Sensor und Aktor träge. Setzt man den Stellwertumgekehrt zu klein, kann ein Doppelklick nur noch durch hektisches Drücken ausgelöst werden. 

Durch den beschrieben _pull-down_ Widerstand, muss aufgrund der verwendeten _OneButton_ Bibliothek [[Her13]](https://github.com/ddi2018/Smart-Home/wiki/Literatur) das Objekte folgendermaßen instantiiert werden: _OneButton _ _button(ButtonPin, false)_. Der Parameter _false_ gibt an, dassder angeschlossene Taster nicht _lowaktiv_ ist. 

Initialisiert wird der Taster mittels der Methode _setupButton_ ab Zeile 330. Dabei werden die zuvor erwähnten Parameter _ticks_ und _pressTick_ sübergeben. Darüber hinaus werden dem Taster vier Funktionalitäten hinzugefügt, welche jeweils ihre eigene Rückrufmethodeerhalten: _onSingleClick()_, _onDoubleClick()_ , _onLongPress()_ und _onLongPress-Stop()_. Der interne Ablauf ist in jeder der Methode identisch. Zunächst wird der Zähler der Knopfbetätigungen mit Ausnahme des Doppelklicks um eins inkrementiert. Danachwerden die Nutzdaten mit dem Kennzeichnerdatamarkiert und mittels des Parameters _clickEvent_ das ausgelöste Klickmuster festgehalten. Im Anschluss wird die Nachricht über den MQTT-Kanal _pub/Sensor/Smart-Button/SUFFIX_ versendet. Sollte das Modul mit einem Rechner verbunden sein, erhält man zusätzlich die Meldung, ob die Nutzdaten erfolgreich versendet werden konnten oder nicht. Im Falle eines Fehlers versucht das Modul nicht erneut die Daten an den Broker zu versenden.

Anwendungsfälle für den einfachen Klick sind das klassische An- bzw. Ausschalten von Aktoren. Durch das Doppelklicken ist es dem Nutzer möglich mit einem Knopf auch mehrere Aktoren zu steuern. So könnte per Doppelklick beispielsweise das Gerät gewechseltwerden. Für die Funktionen _LongPress_ und _LongPressStop_ wurde an das Dimmen oder Umstellen der Farbe einer Lampe gedacht. Solange der Taster lange gedrückt wird, ändertsich die Farbe bis der Taster wieder losgelassen wird.