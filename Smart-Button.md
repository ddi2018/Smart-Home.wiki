# Erstellen eines Smart Buttonmoduls
## Einleitung
In folgender Abbildung ist das Hardwaremodul Smart-Button dargestellt. Im unteren Bereich der Platine ist die Baugruppe zur Spannungsversorgung zu sehen. Rechts davon erkennt man die Taster zum Auslösen des Resets und des Programmiermodus. Die Programmierschnittstelle befindet sich auf der gegenüberliegenden Seite der Platine. In der Mitte des Moduls erkennt man den markanten roten Taster.

![](https://github.com/ddi2018/Smart-Home/blob/master/Smarttaster.png "Platine des IoT Sensors Smart-Button")

Dieser rote Taster ist über GPIO10 mit dem ESP-12E Modul verbunden. In Abbildung X erkennt man, wie der Taster verschaltet ist. Mittels des 10 kW Pull-Down Widerstandes R2 wird GPIO10, solange der Taster nicht betätigt wird, mit Masse verbunden. Drückt man nun Taster S3, so liegt am Pin 3.3 V an und das Modul registriert einen Klick.

![](https://github.com/ddi2018/Smart-Home/blob/master/Smarttaster%20Schaltkreis.png "Schaltplanausschnitt Smart-Button")

## Schnittstelle
Der Mikrocontroller ist mit dem großen Taster, welcher sich mittig auf der Platine befin-det, in der Lage, vier unterschiedliche Klickmuster zu erkennen.Die Eingabeparameter werden mittels des Kanalssub/Sensor/Smart-Button/SUFFIX empfangen und sind in der Tabelle aufgelistet. Das Suffix ist eine ganze Zahl, richtet sichnach der Anzahl von Smart-Button Modulen im Netzwerk und wird vom Namensverga-bedienst verwaltet und zugewiesen.

![Eingabeschnittstellen des Sensors Smart-Button](https://github.com/ddi2018/Smart-Home/blob/master/Tabelle1.png)


