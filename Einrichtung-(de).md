# Achtung: Veraltet
Dieses Repository und dazugehörige Wiki werden nicht gepflegt. Das aktuelle Projekt eines Abstandmessgerätes ist der [OpenBikeSensor](https://github.com/Friends-of-OpenBikeSensor). 

# Einrichtung
Damit die Daten später gut zusammengeführt werden können, sollten die Uhren der Kamera und des Smartphones möglichst genau eingestellt sein oder zumindest gleich. Bei guter Ortskenntnis und einer Software, die die gemessenen Abstandswerte auf einer Karte darstellt, ist die Uhrzeit nicht so wichtig.

## Lenkerbreite im Radmesser einstellen

Mit der App [BLE Scanner](https://play.google.com/store/apps/details?id=com.macdom.ble.blescanner) stellt man die Breite in Zentimetern von der linken Kante des Sensors zur linken Kante des Lenkers bzw. des am weistesten abstehenden Punktes des Fahrrads ein. Dieser Wert wird dann automatisch vom gemessenen Abstand abgezogen, der per Bluetooth als Puls an das Smartphone gesendet wird.

  * Connect drücken beim "Polar H7 xxxxxx"-Gerät -> Ganz unten "Custom Service" öffnen -> Bei "Custom Characteristic" auf das "W" drücken. Wert in Zentimetern eingeben und OK drücken. Der Wert ist nun im Radmesser eingespeichert und die App kann wieder deinstalliert werden.

![](https://github.com/tobst/radmesserS/blob/master/images/screenshots/blescanner/ble_scanner_1_800x800.jpg)
![](https://github.com/tobst/radmesserS/blob/master/images/screenshots/blescanner/ble_scanner_2_800x800.jpg)
![](https://github.com/tobst/radmesserS/blob/master/images/screenshots/blescanner/ble_scanner_3_800x800.jpg)
![](https://github.com/tobst/radmesserS/blob/master/images/screenshots/blescanner/ble_scanner_4_800x800.jpg)
![](https://github.com/tobst/radmesserS/blob/master/images/screenshots/blescanner/ble_scanner_5_800x800.jpg)

## Befestigung am Fahrrad

An meinem Fahrrad habe ich den Radmesser an der Unterseite des Oberrohrs befestigt. Am Radmesser gibt es zur Befestigung an der Oberseite zwei abgerundete "Schlaufen" durch die man Kabelbinder durchschieben kann; oder auch ein Band oder ähnliches. Letzteres ist besser, damit man es im Regen abnehmen kann. Das Gehäuse ist nämlich nicht regendicht.

Eingetragen als Offset (Breite des Lenkers von der Mitte bis zur Außenkante links) im Gerät habe ich 43 cm; das erledigt man mit der App "BLE Scanner", siehe unten.

Der Lenker meines Fahrrads ist von der Fahrradmitte aus gemessen bis zur äußersten Außenkante (inklusive Rückspiegel) 45 cm breit. Da der Abstandsmesser mittig am Fahrrad angebracht ist und circa 4 cm breit ist, habe ich die halbe Gehäusebreite vom Offsetwert abgezogen.

FIXME Höhe sollte auch relevant sein bei der Montage, damit die Karroserie ausgewertet wird und nicht die (runde) Stelle ab den Fenstern, FIXME gibt es überhaupt so große Fahrräder.

FIXME Ausrichtung möglichst waagerecht? FIXME

![](https://github.com/tobst/radmesserS/blob/master/images/mounting_0_800x800.jpg)

## RunnerUp konfigurieren

### Mit Radmesser koppeln
Mit der App [RunnerUp](https://play.google.com/store/apps/details?id=org.runnerup) werden die Daten vom RadmesserS aufgenommen. Der Radmesser wird als Pulssensor in der App hinzugefügt und wenn man unterwegs ist, werden dessen Daten über diese App aufgezeichnet. Später können die Daten über eine entsprechende Software mit den GPS-Daten und dem Video zusammengeführt werden.

  * Settings -> Heart Rate Monitor -> Scan -> "Bluetooth SMART (BLE)" -> "Polar H7 xxxxxx" -> Connect -> raus aus Einstellungen -> Hauptmenü -> "Start GPS" -> Unten rechts wird jetzt ein Herzsymbol angezeigt mit dem aktuellen Abstand.

<WRAP round important>
Bei Smartphones von Samsung darf nicht der Batterie-Sparmodus aktiviert sein, weil dann kein GPS verfügbar ist, sobald das Display länger als ein paar Minuten aus ist. Bei anderen Smartphones könnte das ähnlich sein.
</WRAP>

![](https://github.com/tobst/radmesserS/blob/master/images/screenshots/runnerup/runnerup_1_800x800.jpg)
![](https://github.com/tobst/radmesserS/blob/master/images/screenshots/runnerup/runnerup_2_800x800.jpg)
![](https://github.com/tobst/radmesserS/blob/master/images/screenshots/runnerup/runnerup_3_800x800.jpg)
![](https://github.com/tobst/radmesserS/blob/master/images/screenshots/runnerup/runnerup_4_800x800.jpg)
![](https://github.com/tobst/radmesserS/blob/master/images/screenshots/runnerup/runnerup_5_800x800.jpg)
![](https://github.com/tobst/radmesserS/blob/master/images/screenshots/runnerup/runnerup_6_800x800.jpg)
![](https://github.com/tobst/radmesserS/blob/master/images/screenshots/runnerup/runnerup_7_800x800.jpg)
![](https://github.com/tobst/radmesserS/blob/master/images/screenshots/runnerup/runnerup_8_800x800.jpg)
![](https://github.com/tobst/radmesserS/blob/master/images/screenshots/runnerup/runnerup_9_800x800.jpg)
![](https://github.com/tobst/radmesserS/blob/master/images/screenshots/runnerup/runnerup_10_800x800.jpg)

### Export der Daten

In RunnerUp auf "History" drücken, die Aktivität auswählen mit einem Druck und diese dann teilen und so irgendwohin speichern oder versenden. Format muss "gpx" sein.

Alternativ lässt sich RunnerUp auch so konfigurieren, dass automatisch alle aufgezeichneten Tracks in ein Verzeichnis auf dem Smartphone abgelegt werden. Dann ist keine Interaktion notwendig. Dies bietet sich an, wenn man z. B. Syncthing nutzt, um Daten zwischen Smartphone und PC zu synchronisieren.

Zum Einrichten öffnet man die "Settings", drückt dann auf "Accounts" und drückt den "Connect"-Knopf rechts des kleinen Verzeichnis-Symbols an.

![](https://github.com/tobst/radmesserS/blob/master/images/screenshots/runnerup/export/runnerup_export_to_directory_1_800x800.jpg)

Dann wählt man das Zielverzeichnis aus und stellt als Format "GPX" ein.

![](https://github.com/tobst/radmesserS/blob/master/images/screenshots/runnerup/export/runnerup_export_to_directory_2_800x800.jpg)

Dann aktiviert man "Automatic Upload" und drückt dann "OK".

![](https://github.com/tobst/radmesserS/blob/master/images/screenshots/runnerup/export/runnerup_export_to_directory_3_800x800.jpg)

![](https://github.com/tobst/radmesserS/blob/master/images/screenshots/runnerup/export/runnerup_export_to_directory_4_800x800.jpg)
