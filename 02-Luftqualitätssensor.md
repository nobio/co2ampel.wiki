# Luftqualitätssensor mit BME680

## BME680
Verwendeters Entwicklerboard von Joy-IT: https://joy-it.net/de/products/SEN-BME680
[[/images/SEN-BME680-03g.png|BME680 von Joy-IT]]

[Data Sheet](https://joy-it.net/files/files/Produkte/SEN-BME680/SEN-BME680-Anleitung-27-05-19.pdf)


## Verschaltung
PIN Wemo D1 Mini Pro/NodeMCU | Port bme680 | Bemerkung
---------------------|-------------|-------------------------------
3V                   | VCC         | Spannung
GND                  | GND         | Masse
D1                   | SCL         | SDI/SDA (I2C Communication)
D2                   | SDA         | SCK/SCL (I2C Communication)
D6                   | -           | LED (grün)
D7                   | -           | LED (rot)
D7                   | -           | LED (rot)
A0                   | -           | Potentiomenter zum Einstellen des Triggerlevels

## Wemo D1 Mini Pro
### Pinout
[[/images/WeMosD1Mini_pinout.png|Pinout Wemo D1 Mini Pro]]

### Komplette Pinbelegung

Pin    |Function                        |ESP-8266 Pin
-------|--------------------------------|--------------------------
TX     |TXD                             |TXD
RX     |RXD                             |RXD
A0     |Analog input, max 3.3V input    |A0
D0     |IO                              |GPIO16
D1     |IO, SCL                         |GPIO5
D2     |IO, SDA	                        |GPIO4
D3     |IO, 10k Pull-up	                |GPIO0
D4     |IO, 10k Pull-up, BUILTIN_LED    |GPIO2
D5     |IO, SCK	                        |GPIO14
D6     |IO, MISO                        |GPIO12
D7     |IO, MOSI                        |GPIO13
D8     |IO, 10k Pull-down, SS           |GPIO15
G      |Ground	                        |GND
5V     |5V	                        |-
3V3    |3.3V	                        |3.3V
RST    |Reset	                        |RST

## Programmierung
Lib: BlueDot BME680 Library by BlueDot