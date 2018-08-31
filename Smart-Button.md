# Erstellen eines Smart Buttonmoduls
## Einleitung
In folgender Abbildung ist das Hardwaremodul Smart-Button dargestellt. Im unteren Bereich der Platine ist die Baugruppe zur Spannungsversorgung zu sehen. Rechts davon erkennt man die Taster zum Auslösen des Resets und des Programmiermodus. Die Programmierschnittstelle befindet sich auf der gegenüberliegenden Seite der Platine. In der Mitte des Moduls erkennt man den markanten roten Taster.

![](https://github.com/ddi2018/Smart-Home/blob/master/Smarttaster.png "Platine des IoT Sensors Smart-Button")

Dieser rote Taster ist über GPIO10 mit dem ESP-12E Modul verbunden. In Abbildung X erkennt man, wie der Taster verschaltet ist. Mittels des 10 kW Pull-Down Widerstandes R2 wird GPIO10, solange der Taster nicht betätigt wird, mit Masse verbunden. Drückt man nun Taster S3, so liegt am Pin 3.3 V an und das Modul registriert einen Klick.

![](https://github.com/ddi2018/Smart-Home/blob/master/Smarttaster%20Schaltkreis.png "Schaltplanausschnitt Smart-Button")

## Software