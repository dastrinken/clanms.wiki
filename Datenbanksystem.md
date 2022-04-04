# Inhalt
1. Systemumgebung und Software
2. Modelle
3. Umsetzung
# Systemumgebung und Software
Im folgenden Abschnitt wird genauer auf die zum Zeitpunkt der Entwicklung verwendete Systemumgebung eingegangen. Andere mögliche Systemumgebungen müssen noch getestet werden und werden dann (sofern getestet) zu einem späteren Zeitpunkt als "alternative getestete Systeme" hier veröffentlicht. Jedoch sollten grundsätzlich alle (zu dem hier aufgeführten) vergleichbaren Systeme für den Einsatz des CMS möglich sein. Rückmeldung zu Problemen (und auch Erfolgreichen implementierungen auf anderen Systemen) sind erwünscht.
## Systemumgebung Server
* Betriebssystem Server: Ubuntu 20.04.3 LTS
* Kernel: GNU/Linux 5.4.0-90-generic x86_64
* Datenbankserver: MariaDB 10.6.5
* Datenbankclient: libmysql- mysqlnd 7.4.27
* Server-Zeichensatz: UTF-8 Unicode (utf8mb4)
* Storage-Engine: InnoDB
* PHP 7.4.27
## Empfohlene Tools
* phpMyAdmin (zum Zeitpunkt der Entwicklung verwendet: v4.9.5deb2)
* Apache2 Webserver 2.4.41 (Ubuntu) oder vergleichbar
# Datenbankmodell
Das Datenbankmodell soll alle Bauteile der Software und deren Beziehung zueinander aus Sicht der Datenbank abbilden.
![Datenbankmodell](https://github.com/dastrinken/clanms/blob/main/ressources/documentation/ClanMS-Datenbank.jpg)
