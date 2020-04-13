Dieses Projekt wird verwendet, um Daten von SMA Wechselrichtern zu empfangen, die Daten auf einer Website darzustellen und einen täglichen Report zu senden.
Es wird auf der YASDI-Bibliothek aufgebaut: https://www.sma.de/produkte/monitoring-control/yasdi.html
Somit werden auch lediglich Geräte unterstützt, die ausdrücklich durch YASDI supportet werden.

Die Entwicklung dieses Projektes findet auf einem Raspberry Pi statt. Dies ist auch die zu bevorzugende Hardware für den späteren Betrieb.

## Installation
### Installation der aktuellen Raspbian lite version auf einer SD karte
Die aktuelle lite-Version von Raspbian auf der offiziellen Seite herunterladen und auf eine SD-Karte flashen. Ich nutze dazu bevorzugt das Programm https://www.balena.io/etcher/


### Zugang zu Raspberry sicherstellen
Für die folgenden Schritte muss der Zugriff auf den Raspberry sichergestellt werden, um Befehle einzugeben. Es sollte also entweder eine Tastatur und Bildschirm angeschlossen werden **oder** der SSH-Zugriff zugelassen werden.

SSH aktivieren (nur wenn nicht mit Bildschirm und Tastatur gearbeitet wird): Ich aktiviere SSH direkt nach dem Flashen der SD-Karte durch das anlegen der Datei "ssh" ohne Dateiendung auf der boot-partition der SD-Kare (siehe: http://raspberry.tips/raspberrypi-tutorials/ssh-am-raspberry-pi-aktivieren-neue-methode-mit-raspbian-25-11-2016)

Erster login (ohne SSH): SD-Karte in Raspberry einsetzen und mit Spannung versorgen. Auf dem Bildschirm sollte nach dem Bootvorgang die Aufforderung zum Login erscheinen. Der Benutzername ist pi und das Passwort raspberry.

Erster login (mit SSH):
Vor dem Start auch ein Netzwerkkabel anschließen (Es kann später auch auf WLAN umgestiegen werden). Die IP-Adresse des Raspberrys herausfinden (z.B. in der FritzBox nachsehen). Nehmen wir an sie wäre 192.168.178.10.
Auf der Kommandozeile (egal ob unter Windows oder Linux)
`ssh pi@192.168.178.10` 
eingeben und mit Enter bestätigen. Darauf sollten einige Sicherheitsabfragen kommen. Danach das Passwort raspberry eingeben und mit Enter bestätigen.

