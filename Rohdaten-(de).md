# Was die Rohdaten enthalten

In der exportierten GPX-Datei sind die einzelnen Punkte alle x Zeit enthalten, aus denen sich die gefahrene Strecke ergibt und zwischendrin auch für jede Sekunde der gemessene Abstand in Zentimetern (als Pulsdaten (:hr = Heart Rate) gekennzeichnet). Der maximale Wert von 255 kommt vom Sensor; größere Werte werden nicht erfasst. Da alle Daten einen Zeitstempel enthalten, lässt sich auch ohne spezielle Software eine Zuordnung zu den Abständen eines Videos realisieren, sofern die Zeiten auf Kamera und Smartphone übereinstimmen. Wenn die Uhrzeiten nicht ganz stimmen, so muss man den Unterschied ermitteln und das dann immer umrechnen.

Ein Datensatz mit Abstandsdaten (als Puls angegeben) sieht so aus:

````
  <trkpt lon="8.123456" lat="48.123456">
    <time>2019-07-20T17:57:36Z</time>
    <extensions>
      <gpxtpx:TrackPointExtension>
      <gpxtpx:hr>95</gpxtpx:hr>
      </gpxtpx:TrackPointExtension>
    </extensions>
  </trkpt>
````

Es ist möglich, noch viele Daten mehr wie Genauigkeit, Geschwindigkeit usw. in der GPX-Datei hinterlegen zu lassen, wenn man in RunnerUp den Haken für "Genauigkeit hinzufügen" aktiviert

## Zeitzone und Uhrzeit

Je nach App können die Uhrzeiten als UTC+0 (das Z am Ende von ''2019-07-20T17:57:36Z'' [steht für Zero](https://www.w3.org/TR/NOTE-datetime)) gespeichert sein. In Deutschland entspricht die Winterzeit (Normalzeit) UTC+1 und die Sommerzeit UTC+2. D. h. aktuell (Juli 2019) auf dieses Beispiel bezogen ist die Uhrzeit in den Rohdaten (GPX-Datei) zwei Stunden weniger als auf der Kamera, die die Sommerzeit anzeigt. D. h. die Szene auf der Kamera ist für obiges Beispiel bei ''19:57:36'' zu finden. Das ist aber nur relevant, wenn man die Daten direkt im Texteditor bearbeitet. Verwendet man einen GPX-Betrachter, dann werden dort die Uhrzeiten in der Regel richtig angezeigt.
