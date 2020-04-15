Dieses Projekt wird verwendet, um Daten von SMA Wechselrichtern zu empfangen, die Daten auf einer Website darzustellen und einen täglichen Report zu senden.
Es wird auf der YASDI-Bibliothek aufgebaut: https://www.sma.de/produkte/monitoring-control/yasdi.html
Somit werden auch lediglich Geräte unterstützt, die ausdrücklich durch YASDI supportet werden.

Die Entwicklung dieses Projektes findet auf einem Raspberry Pi statt. Dies ist auch die zu bevorzugende Hardware für den späteren Betrieb.

## Installation
### Installation der aktuellen Raspbian lite version auf einer SD-Karte
Die aktuelle lite-Version von Raspbian auf der offiziellen Seite herunterladen und auf eine SD-Karte flashen. Ich nutze dazu bevorzugt das Programm https://www.balena.io/etcher/


### Zugang zu Raspberry sicherstellen
Für die folgenden Schritte muss der Zugriff auf den Raspberry sichergestellt werden, um Befehle einzugeben. Es sollte also entweder eine Tastatur und Bildschirm angeschlossen werden **oder** der SSH-Zugriff zugelassen werden.

SSH aktivieren (nur wenn nicht mit Bildschirm und Tastatur gearbeitet wird): Ich aktiviere SSH direkt nach dem Flashen der SD-Karte durch das anlegen der Datei "ssh" ohne Dateiendung auf der boot-partition der SD-Kare (siehe: http://raspberry.tips/raspberrypi-tutorials/ssh-am-raspberry-pi-aktivieren-neue-methode-mit-raspbian-25-11-2016)

Erster login (ohne SSH): SD-Karte in Raspberry einsetzen und mit Spannung versorgen. Auf dem Bildschirm sollte nach dem Bootvorgang die Aufforderung zum Login erscheinen. Der Benutzername ist pi und das Passwort raspberry. Sollte der login scheintern versucht einmal das Passwort raspberrz, da die Tastatur häufig auf Englisch eingestellt ist.

Erster login (mit SSH):
Vor dem Start auch ein Netzwerkkabel anschließen (Es kann später auch auf WLAN umgestiegen werden). Die IP-Adresse des Raspberrys herausfinden (z.B. in der FritzBox nachsehen). Nehmen wir an sie wäre 192.168.178.10.
Auf der Kommandozeile (egal ob unter Windows oder Linux)
`ssh pi@192.168.178.10` 
eingeben und mit Enter bestätigen. Darauf sollten einige Sicherheitsabfragen kommen. Danach das Passwort raspberry eingeben und mit Enter bestätigen. Nun solltet ihr auf dem Raspberry sein, was daran zu erkennen ist, dass vor dem Cursor nun `pi@raspberrypi:~ $ ` steht.


### Basiseinstellungen des Raspberrys
Gebt nun den Befehl `sudo raspi-config` ein und bestätigt mit Enter.
1. Arbeitet ihr mit Tastatur solltet ihr als erstes das Tastaturlayout unter "4 Localisation Options" und "I3 Change Keyboard Layout" auf deutsch umstellen. Bei reinem SSH-Zugriff ist dies nicht notwendig.
1. Ändert das Passwort des Benutzers pi unter "1 Change User Password"
1. Falls ihr statt eines LAN-Kabels das WLAN nutzen möchtet geht auf "2 Network Options" und "N2 Wi-fi" und gebt bei SSID euren WLAN-Namen ein und anschließend das Passwort.
1. Passt unter "4 Localisation Options" und "I2 Change Timezone" die Zeitzone auf Europa, Berlin an, da sonst eure Daten später um eine Stunde versetzt angezeigt werden.
1. Bestätigt mit Finish und führt einen Neustart durch, falls ihr danach gefragt werdet.

### Repository clonen
Nach dem Neustart loggt ihr euch nun wieder ein als Nutzer pi und mit eurem neu vergebenen Passwort.
Danach führt ihr die folgenden Befehle aus um euren Raspberry erst einmal auf den neusten Stand zu bringen:
1. `sudo apt-get update` 
1. `sudo apt-get upgrade -y`
1. `sudo apt-get install git -y`
1. `git clone https://github.com/kletty/sma_datalogger.git` Wichtig ist, dass ihr euch zu diesem Zeitpunkt im Verzeichnis befindet, was daran zu erkennen ist, dass die Kommandozeile mit `pi@raspberrypi:~ $` beginnt. Sollte sie solltet ihr euch wo anders befinden (z.B. `pi@raspberrypi:/etc $`), dann kommt ihr mit `cd ~` zurück.

### Installation durchführen
1. `cd sma_datalogger/`, um in das eben geclonte Repository zu wechseln
1. `sudo chmod +x install.sh`, um das Installationsscript ausführbar zu machen
1. `./install.sh`, um das Installationsscript aufzurufen.
1. Warten, bis alles durchgeführt wurde

### Einstellungen für Email-Report
Um den täglichen Report als Mail versenden zu können, benötigt der Raspi noch einige Einstellungen. Die folgenden Einstellungen sind mit einem Gmail-Account erprobt.
1. `sudo nano ~/.msmtprc`, um die Konfigurationsdatei zu öffnen
1. Folgende Einstellungen einfügen und **USER** und **USERPASSWORD** durch Benutzernamen und Benutzerpasswort ersetzen
```
# Set default values for all following accounts.
defaults
auth           on
tls            on
tls_trust_file /etc/ssl/certs/ca-certificates.crt
logfile        ~/.msmtp.log

# Gmail
account        default
host           smtp.gmail.com
port           587
from           USER@gmail.com
user           USER
password       USERPASSWORD
```
3. Speichern mit Strg+o und anschließend Enter
1. Schließen mit Strg+x
1. `sudo chown pi:pi ~/.msmtprc`
1. `sudo chmod o-r ~/.msmtprc`
1. `sudo chmod g-r ~/.msmtprc`
1. `sudo nano ~/.muttrc`
1. Folgende Einstellungen einfügen und **USER** durch Benutzernamen ersetzen (realname kann frei gewählt werden und wird als Absender angezeigt)
```
set sendmail="/usr/bin/msmtp"
set use_from=yes
set realname="Solar report"
set from=USER@gmail.com
set envelope_from=yes
```
10. Speichern mit Strg+o und anschließend Enter
1. Schließen mit Strg+x
1. Testen der Einstellung durch senden einer Testmail. **recipent@domain.com** ersetzen durch die Emailadresse, an die die Testmail gesendet werden soll!

`echo "Hello this is sending email using msmtp" | msmtp recipent@domain.com`

13. Schaut in euer Postfach, ob ihr die Email empfangen habt.

### Simulation ausführen
Standardmäßig ist das Projekt so aufgebaut, dass ihr euch jetzt erstmal mit simulierten Daten ansehen könnt, ob alles soweit funktioniert.
Dazu mittels `sudo reboot` den Raspberry neustarten und etwa 15 Minuten laufen lassen.
Anschließend im Webbrowser auf einem beliebigen Gerät die Adresse des Raspberrys eingeben und es sollte eine Website angezeigt werden, die in etwa so aussieht:
![Webview](https://user-images.githubusercontent.com/63598047/79316470-a6028080-7f04-11ea-9c12-524936a42792.PNG)


### Verbindung zu Wechselrichter herstellen
Als nächstes muss der RS485-Bus der Wechselrichter mit dem Raspberry verbunden werden. Dazu gibt es 2 Unterschiedliche Möglichkeiten:
* RS485-USB-Stick
* RS485 Modul/Shield + UART von Raspberry

Ich verwende die erste möglichkeit, da solche Sticksfür <5€ bereits zu kaufen sind und die Handhabung etwas einfacher ist. Es müssen lediglich die beiden Datenleitungen "A"="D+" und "B"="D-" verbunden werden. Wenn der Raspi das Ende des Datenbusses darstellt, müssen die beiden Klemmen noch über einen 120 Ohm Widerstand miteinander verbunden werden. In meinem Aufbau übernimmt noch eine Sunny Webbox, die parallel am Bus hängt diesen Abschluss.

### yasdi.ini konfigurieren
Für den ersten Verbindungsversuch empfehle ich die Verwendung der yasdi-shell, die von SMA bereitgestellt wurde. Hiermit lassen sich die Einstellungen am besten testen.
1. `cd ~/sma_datalogger/yasdi/projects/generic-cmake/`, um in den yasdi-shell Ordner zu gelangen
1. `export LD_LIBRARY_PATH=.`
1. `./yasdishell`, um die yasdi-shell zu starten

Hierdurch erscheint eine Ausgabe, die in etwa dieser entsprechen sollte:
```
************************************************************

YASDI Mini Shell (build for Linux)

(This is an test program using YASDI)

************************************************************
Switching driver 'COM1' on...false

WARNING: No drivers are online! YASDI can't communicate with devices!
Command ('?' for help):
```
Damit zeigt die Shell an, dass sie die RS485-Schnittstelle nicht in Betrieb nehmen konnte. Mit Strg+c beenden wir nun erstmal die yasdi-shell und öffnen mit
`nano yasdi.ini` die Konfigurationsdatei der yasdi-shell.

Die Relevanteste Zeile in dieser Datei ist für uns: `Device=/dev/ttyAMA0`. In dieser Zeile wird festgelegt, welche Serielle Schnittstelle genutzt wird. ttyAMA0 ist für ältere Raspberrys die eingebaute UART-Schnittstelle, die mittels RS485-Shield/Modul für die Kommunikation mit den Wechselrichtern verwendet werden kann. Bei Raspberrys mit WLAN (3B, 3B+, 3A+, Pi Zero W, Pi Zero WH) wird diese Schnittstelle jedoch für das Bluetooth-Modul verwendet. Hier sollte die Zeile zu `Device=/dev/serial0` geändert werden, um die eingebaute UART-Schnittstelle auszuwählen. Vorher muss jedoch über raspi-config über interfacing options die Serial console deaktiviert werden und die Serial hardware aktiviert sein.

Um einen RS485-USB-Stick zu verwenden sollte in der Zeile `Device=/dev/ttyUSB0` eingetragen werden. Mit dem Befehl `ls /dev/ ` kann man sich alle verfügbaren Geräte anzeigen lassen. Durch zweimaliges ausführen des Befehls einmal mit angestecktem und einmal ohne RS485-USB-Stick und anschließendem Vergleich lässt sich die richtige Schnittstelle leicht herausfinden.

Nachdem die gewünschte Schnittstelle in der yasdi.ini Datei eingetragen wurde wird die Datei mit Strg+o, Enter und Strg+x gespeichert und geschlossen. Anschließend wird die yasdi-shell erneut aufgerufen mit `./yasdishell`. Die Ausgabe sollte nun 
```
************************************************************

YASDI Mini Shell (build for Linux)

(This is an test program using YASDI)

************************************************************
Switching driver 'COM1' on...success

Command ('?' for help):
```
lauten. Ist dies der Fall, konnte die gewünschte Schnittstelle erfolgreich aktiviert werden. Ob nun auch erfolgreich mit den Wechselrichter(n) kommuniziert werden kann, kann ebenfalls in dieser shell getestet werden. Wird als Befehl ein e in die yasdi-shell eingetragen und mit Enter bestätigt wird nach verfügbaren Geräten gesucht. Ist auch dies erfolgreich steht den nächsten Schritten nichts entgegen.
Mit `cp yasdi.ini ../datalogger/build-gcc/ ` wird die eben erstellte und getestete Konfiguration in das Verzeichnis der Datenlogger-Anwendung kopiert.

### Datenlogger-Anwendung anpassen
In diesem Schritt werden wir die Datenlogger-Anwendung umbauen, sodass sie nicht mehr simulierte Daten verwendet sondern stattdessen Messwerte von den vorhandenen Wechselrichtern nutzt.
1. `cd ~/sma_datalogger/yasdi/projects/datalogger/build-gcc/`, um in den build-ordner der Anwendung zu wechseln.
1. `nano ../datalogger.c`, um den Programm-Code zu öffnen
1. Mit den Pfeiltasten zur Zeile `#define Simulation` gehen und "//" davor setzen, sodass die Zeile `//#define Simulation` lautet
1. Eineige Zeilen weiter nach unten gehen und in der Zeile `char ExpectedNumberOfDevices = 4;   //How many devices are connected` die 4 durch die Anzahl der vorhandenen Wechselrichter ersetzen z.B. 3
1. In der Zeile darunter die Maximalleistungen der Wechselrichter eingeben in der Reihenfolge, wie sie durch die yasdi-shell vorher gefunden wurden z.B. `double MaxPacValues[] = {1000.0, 2000.0, 3000.0}; //Maximum Power of the devices`, wenn der erste Wechselrichter 1kW, der zweite 2kW und der dritte 3kW hat. Die Anzahl der Werte muss mit der Anzahl der Geräte des vorherigen Schritts übereinstimmen!!!
1. In der Zeile darunter den Zeitabstand in Sekunden zwischen 2 Abfragen definieren. Standardmäßig sind hier 300 Sekunden definiert, also 5 Minuten. In diesem Intervall wird der Graph der Erträge aktualisiert, was je nach verwendeter Hardware (Raspberry Pi 1,2,3 oder 4) bis zu 1 Minute (Raspberry 1B) dauern kann (Raspberry 3B ca. 20sec).
1. In der Zeile darunter die Uhrzeit definieren, wann die tägliche Email versendet werden soll. Diese sollte erst gesendet werden, nachdem die Sonne untergegangen ist, also z.B. um 21 Uhr: `long HourWhenEmailIsSend = 21;      //At what time the email conaining the daily statistics shall be send (21 = 9pm)`
1. Als letztes müssen noch die Empfänger des täglichen reports definiert werden. Dazu In der Zeile darunter alle Emailadressen durch Leerzeichen voneinender getrennt zwischen den "" einfügen. Also z.B. ` char DailyMailReceivers[] = "empfaenger1@mail.com empfaenger2@mail.com empfaenger3@mail.com";`, um den Tagesreport an die Emailadressen empfaenger1@mail.com, empfaenger2@mail.com und empfaenger3@mail.com zu senden.

Anschließend mit Strg+o, Enter speichern und anschließend mit Strg+x schließen.

Nun muss die eben angepasste Software übersetzt werden, was durch ausführen des Befehls `make` gestartet wird. Die Ausgabe des Prozesses sollte in etwa so aussehen:
```
pi@raspberrypi:~/sma_datalogger/yasdi/projects/datalogger/build-gcc $ make
[ 51%] Built target yasdi
[ 86%] Built target yasdimaster
Scanning dependencies of target datalogger
[ 88%] Building C object CMakeFiles/datalogger.dir/datalogger.o
[ 91%] Linking C executable datalogger
[ 91%] Built target datalogger
[ 95%] Built target yasdi_drv_ip
[100%] Built target yasdi_drv_serial
```
Sollten hier Fehler erscheinen ist vermutlich in den Schritten eben ein Fehler unterlaufen (z.B. ein ; gelöscht etc.). Diese Fehler müssen behoben werden und der `make` Befehl erneut aufgerufen werden, bis der Prozess erfolgreich durchläuft.

Anschließend muss zuerst der Systemprozess des Datenloggers gestoppt werden mittels 
`sudo systemctl stop smadatalogger.service` und anschließend das datenlogger-Programm gestartet werden mittels `./datalogger`. Die Ausgaben auf der Konsole geben Aufschluss darüber, ob alles soweit klappt, oder was schief laufen könnte.