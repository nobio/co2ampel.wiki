# CO2 Ampel - Weihnachtsprojekt 2020
## 0. Installation
* BSEC-Libs über Scetch->Bibliothek einbinden->.ZIP Bibliothek hinzufügen... (Dateiauswahl: `BSEC-Arduino-library-master.zip` (siehe dieses Reep)
* Anpassungen der platform.txt gem. https://github.com/BoschSensortec/BSEC-Arduino-library; platform.txt befindet sich unter: `/Users/<User>/Library/Arduino15/packages/esp8266/hardware/esp8266/2.5.2/platform.txt`

## 1. Beschreibung
Es soll eine CO2-Ampel gebaut werden, die eine Anzeige über die Luftqualität enthält und warnt, wenn die Luftqualität sinkt und der Raum gelüftet werden sollte.

Der ESP liest alle paar Minuten den Luftqualitäts-Sensor aus und entscheidet, ob die Luft gut ist. Bei guter Luftqualität leuchtet eine grüne LED und bei schlechter Luftqualität eine rote (aus Gründen der Stromsparsamkeit können die LEDs auch periodisch blinken). 

Der entscheidende Parameter, der gemesen wird, ist der `IAQ`: **I**ndoor **A**ir **Q**uality (Index). Üblicherweise wird er wie folgt kategorisiert:
[[/images/IAQ Categories.jpeg|IAQ-Kategorien]]


## 2. User Interface
[[/images/CO2-Ampel-UI.png|UI der CO2 Ampel]]

Element                            | Beschreibung
-----------------------------------|-----------------------------------------
LED Status (grün)                  | Gibt den Status des Programms an: RampUp-Phase: schnell blinken, Lüftmodus: langsam blinken, Normal: aus
LED Luftqualität schlecht (rot)    | IAQ > 150: LED on, IAQ < 150: LED off
LED Luftqualität gut (grün)        | IAQ < 150: LED on, IAQ > 150: LED off

## 3. Progammablauf
[[/images/diagram.svg|Programmablauf]]

### 2.1 Ramp-Up Phase
Während der Aufheizphase des BME680 (ca. 5 Minuten) nach Einschalten des ESP sind Messergebnisse nicht sinnvoll verwertbar. Daher (siehe 2.5 Programmablauf) wird in der Ramp-Up Phase (Status) die Messung ausgesetzt. Die Status-LED blinkt schnell.

Allerdings wird regelmäßig (1min) die `IAQ-Accuracy` gemessen. Diese kann 4 Werte annehmen:

IAQ-Accuracy         | Beschreibung
---------------------|------------------------------------------------------
0                    | Könnte entweder bedeuten: Die BSEC wurde gerade gestartet, und der Sensor stabilisiert sich (dies dauert normalerweise 5 min im LP-Modus oder 20min im ULP-Modus); oder es gab eine Zeitverletzung (d.h. die BSEC wurde zu früh oder zu spät gerufen), die durch eine Warnung/Fehlerflagge der BSEC angezeigt werden sollte,
1                    | Die Hintergrundgeschichte der BSEC ist unsicher. Dies bedeutet in der Regel, dass die Gassensordaten zu stabil waren, als dass die BSEC ihre Referenzen klar definieren konnte
2                    | Die BSEC hat neue Kalibrierdaten gefunden und wird derzeit kalibriert
3                    | Die BSEC wurde erfolgreich kalibriert

Hat die `IAQ-Accuracy` einen Wert von 3, wird der Status in den Modus `MEASURE` gesetzt, ansonsten in den Modus `RAMPUP`.

### 2.2 Messung
Ist der Status im Modus `MEASURE`, wird alle 1min eine Messung durchgeführt (Timer). Die Messwerte werden über WLAN an einen Server geschickt (MQTT oder Rest-API) um später ausgewertet werden zu können. 
Wird ein `IAQ`-Wert > 150 gemessen, leuchtet die "Schlechte Luftqualität"-LED (rot). Ansonsten die "Gute Luftqualität"-LED (grün). Die Status-LED ist in dieser Phase aus.

(**Achtung**: Siehe 2.1: Wird die `IAQ-Accuracy`mit einem Wert < 3 gemessen, erfolgt keine normale Messung mehr)

### 2.3 Lüft-Modus
Wird der Taster "Lüften" gedrückt, z.B. weil die rote LED leuchtet, wird der Status in den Modus `VENTILATE` gesetzt. Dies bewirkt, dass die IAQ-Messung in einem kürzeren Zyklus (alle 10s) erfolgt. Währenddessen blinkt die Status-LED schnell.

## 4. Schaltung
### 4.1 Verschaltung
PIN ESP8622 NodeMCU | Port bme680 | Bemerkung
--------------------|-------------|-------------------------------
3V                  | VCC         | Spannung
GND                 | GND         | Masse
GND                 | SDO         | Masse (SDO/ADR)
D3                  | SDI         | SDI/SDA (I2C Communication)
D4                  | SCK         | SCK/SCL (I2C Communication)
D6                  | -           | LED (grün)
D7                  | -           | LED (rot)
A0                  | -           | Potentiomenter zum Einstellen des Triggerlevels

[[/images/CO2Ampel_Steckplatine.png|Fritzing Schaltlayout]]

### 4.2 ESP8622 NodeMCU
[[/images/ESP8266-NodeMCU-kit-12-E-pinout-gpio-pin.png|ESP8622 NodeMCU]]

### 4.3 BME680 (BlueDot)
[Data Sheet](https://www.bluedot.space/tutorials/air-quality-measurement-with-the-bme680/)

PIN     | Beschreibung
--------|----------------
CS	|Chip select pin for SPI communication 
VCC	|Powers the sensor                     
SDI/SDA |(MISO) pin for SPI communication (SDA pin for I2C communication)
SCK     |pin for SPI communication (SCL pin for I2C communication)
GND	|Common GND                            
SDO	|SDO (MOSI) pin for SPI communication  

![BME680](https://images-na.ssl-images-amazon.com/images/I/81wu9ce2WPL._SL1500_.jpg)

### 4.4 Potentiometer zum Einstellen des Triggerlevel
Um den Triggerlevel zur Laufzeit einstellen zu können, wird ein Timmerpoti verwendet. Es wird mit 3V und GND verbunden sowie mit dem Analog-Inputpin `A0`. Über diesen werden in der Software Werte zwischen 0 und 1024 geschrieben. 

Der Folgende **Algorithmus** wird angewandt: Der IAQ-Wert wird mit einem berechneten Triggerlevel verglichen. Dieser kann um den Mittelpunkt 150 eingestellt werden. Wie weit er sich "entfernen" kann, bestimmen die Parameter `offset` und `delta'. Dabei gilt:

```
  delta = max - min
  offset = 150 - delta/2
  Eingangswert = I [0; 1024]
  triggervalue t = t(I) = offset + I * delta / 1024
```
