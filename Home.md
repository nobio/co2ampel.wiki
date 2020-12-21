# CO2 Ampel - Weihnachtsprojekt 2020
## 1. Beschreibung
Es soll eine CO2-Ampel gebaut werden, die eine Anzeige über die Luftqualität enthält und warnt, wenn die Luftqualität sinkt und der Raum gelüftet werden sollte.

Der ESP liest alle paar Minuten den Luftqualitäts-Sensor aus und entscheidet, ob die Luft gut ist. Bei guter Luftqualität leuchtet eine grüne LED und bei schlechter Luftqualität eine rote (aus Gründen der Stromsparsamkeit können die LEDs auch periodisch blinken). 

## 2 User Interface
[[/images/CO2-Ampel-UI.png|UI der CO2 Ampel]]

## 3 Progammablauf
[[/images/program-flow.svg|Programmablauf]]

### 2.1 Ramp-Up Phase
Während der Aufheizphase des BME680 (ca. 5 Minuten) sind Messergebnisse nicht sinnvoll verwertbar. Daher (siehe 2.5 Programmablauf) wird in der Ramp-Up Phase (Status) die Messung ausgesetzt

### 2.2 Lüft-Modus
Es soll die Möglichkeit geben, einen „Lüftmodus“ zu aktivieren. Dazu muss ein Taster gedrückt werden. Der Liftmodus dauert z.B. 5 Minuten und in dieser Zeit wird die Luftqualität alle paar Sekunden gemessen, sodass eine schnellere Rückmeldung möglich ist (siehe oben: Normale Messung alle paar Minuten). Während der Lüftmodus aktiv ist leuchtet eine grüne LED.

### 2.3 Langzeitmessung
Der ESP soll die Messwerte nicht nur zur direkten rot/grün-Anzeige nutzen sondern auch speichern. Dazu gibt es zwei Stufen:
1. Wenn er mit dem Internet verbunden ist (WLAN), sollen die Messwerte auf einen Server gepusht werden (IOT, http-API, Hosting NAS?)
2. Wenn kein Internet verfügbar ist, sollen die Daten in einen Puffer geschrieben werden. Ist das über einen angeschlossenen USB-Stick möglich?



* IAQ-Accuracy = 0 könnte entweder bedeuten: Die BSEC wurde gerade gestartet, und der Sensor stabilisiert sich (dies dauert normalerweise 5 min im LP-Modus oder 20min im ULP-Modus),
* es gab eine Zeitverletzung (d.h. die BSEC wurde zu früh oder zu spät gerufen), die durch eine Warnung/Fehlerflagge der BSEC angezeigt werden sollte,
* IAQ-Accuracy = 1 bedeutet, dass die Hintergrundgeschichte der BSEC unsicher ist. Dies bedeutet in der Regel, dass die Gassensordaten zu stabil waren, als dass die BSEC ihre Referenzen klar definieren konnte,
* IAQ Accuracy = 2 bedeutet, dass die BSEC neue Kalibrierdaten gefunden hat und derzeit kalibriert,
* IAQ-Accuracy = 3 bedeutet, dass die BSEC erfolgreich kalibriert wurde.