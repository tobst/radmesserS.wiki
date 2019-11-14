# Aufbau und Funktion des RadmesserS
## USB-Anschluss
Das Gerät hat einen von außen zugänglichen Micro-USB-Anschluss zum Aufladen des Akkus und einen Ein-/Aus-Schalter. An ist das Gerät, wenn der Schalter zum USB-Port zeigt.

## Als Pulssensor "getarnt"
Der Radmesser gibt sich per Bluetooth als Pulssensor aus. Über eine App kann man die Daten auf dem Smartphone aufzeichnen und in später mit Videoaufzeichnungen zusammenführen.

## Messungen
Der Sensor misst im Betrieb in jeder Sekunde so schnell und so oft wie möglich die zu dieser Zeit auftretenden Abstände und meldet dann einmal pro Sekunde den kleinsten Wert davon als Puls über Bluetooth. Das sind circa 20 – 40 Werte pro Sekunde. Je näher das Auto, desto schneller eine Messung, weil die Software dann einen Wert bekommt und nicht auf den Timeout wartet.

## Akku
Akku hat eine Kapazität von 1,1 Ah. Das interne Ladegerät 1 A. Wenn das verwendete externe Ladegerät 1 A liefert, sollte der Akku des Abstandsmessers in ca. 1 h geladen sein.

Beim Laden leuchtet eine rote LED im Gehäuse. Das Gerät ist geladen, sobald die grüne LED leuchtet; da jedoch das Gehäuse selbst rot ist, sieht das dann eher aus, wie ein schach leuchtendes rot. Alternativ kann man das Grün etwas am USB-Port leuchten sehen.

## Bilder
![](https://github.com/tobst/radmesserS/blob/master/images/device/device_case_1_800x800.jpg)
![](https://github.com/tobst/radmesserS/blob/master/images/device/device_internals_800x800.jpg)
![](https://github.com/tobst/radmesserS/blob/master/images/device/device_case_2_800x800.jpg)
![](https://github.com/tobst/radmesserS/blob/master/images/device/device_case_3_800x800.jpg)
![](https://github.com/tobst/radmesserS/blob/master/images/device/device_case_4_800x800.jpg)

## Verdrahtung
![](https://github.com/tobst/radmesserS/blob/master/images/device/radmessers-fritzing.png)
![](https://github.com/tobst/radmesserS/blob/master/Pictures/radmesserS-Fritzing_ProtectionBoard.png)