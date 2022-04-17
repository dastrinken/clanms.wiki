# Allgemeine Hinweise und Voraussetzungen
## Wichtig zu beachten!
Die Installation des Systems ist möglich, jedoch sind einige Dinge zu beachten:
(Stand: 15.04.2022)
Der Installer hat aktuell noch Probleme mit Dateiberechtigungen, folgende Dateiberechtigung muss manuell angepasst werden:
   - ./system/db_settings.php (Je nach Benutzerberechtigung, unsere Empfehlung ist: nach dem Upload und vor der Installation einmal manuell auf 0777, nach erfolgreicher Installation wieder auf 0644).

Bitte lese dir die Erläuterungen und Hinweise sowohl hier, als auch im Laufe der Installation genau durch. Viele Fehler können schon dadurch vermieden werden. Solltest du doch einmal nicht weiterkommen und im Wiki keine Hilfe finden, kontaktiere uns einfach.

## Voraussetzungen und Empfehlungen
Nachfolgende "Checkliste" ist Grundvoraussetzung zur Inbetriebnahme von ClanMS, einige Dinge sind zwar nicht zwingend erforderlich, jedoch eindrücklich Empfohlen:
- Zugang zu einem Webserver (unsere Empfehlung: Linux-Webserver mit FTP-Zugang, eingerichtetem PHP 7.x oder neuer und Datenbank, zB. XAMPP)
- Eine eigens für ClanMS erstellte (leere) Datenbank und entsprechender Datenbanknutzer (wenn das System nicht Lokal aufgesetzt wird, bitte aus Sicherheitsgründen unbedingt einen eigenen Benutzer erstellen)
- FTP-Client o.ä. um Dateien zwischen Webserver und PC zu übertragen.
- Heruntergeladenes ClanMS

# Installationsanleitung
## Vorarbeit / Erste Schritte
1. Falls noch nicht geschehen, solltest du als erstes eine neue SQL-Datenbank anlegen (MySQL, MariaDB oder ein anderes kompatibles System). Die Datenbank wird vom Installer automatisch befüllt, du musst hier also nichts selbst einrichten.
*(Bei Problemen mit dem Einrichten einer neuen Datenbank hilft dir zu Not dein Provider)*
2. Du brauchst einen entsprechenden Datenbankbenutzer, der Zugriff (Tabellen erstellen/ändern) auf die eben eingerichtete Datenbank hat.
3. Notiere dir sowohl den Namen der Datenbank, den Benutzer und das Passwort, diese brauchst du im Laufe der Installation.
4. Lade das Projekt (entpackt) in einen entsprechenden Ordner deines Webservers, dafür kannst du zum Beispiel einen FTP-Client nutzen.

## Installation
Sobald sich ClanMS auf deinem Webserver befindet, kann es losgehen. Um die Installation zu starten, rufe einfach in einem Webbrowser deiner Wahl die entsprechende URL auf, unter der du ClanMS hochgeladen hast, du solltest nun automatisch auf die erste Seite des Installers weitergeleitet werden. Hier findest du noch einmal Hinweise auf die Grundvoraussetzungen sowie die Lizenz und weitere Infos.

Der Rest der Installation sollte selbsterklärend ablaufen. Dennoch findest du nachfolgend eine Schritt-für-Schritt Anleitung (Stand 15.04.2022):

### 1. Willkommen

Wie bereits beschrieben, findest du im ersten Schritt einige Informationen, Lizenzhinweise etc. 

![Schritt 1 - Willkommen](https://github.com/dastrinken/clanms/blob/main/ressources/documentation/Install1.png)

### 2. Datenbankzugang

Hier benötigst du die Informationen, die du dir Notieren solltest. Trage hier den Host, die Datenbank und die entsprechenden Zugangsdaten ein. In der Regel kannst du bei Hostname den Standardwert stehen lassen, falls nicht, findest du den richtigen Wert als Information vom Provider deines Webservers (z.B.: Kundenportal, Servermaske o.ä.)
![Schritt 2 - Datenbank](https://github.com/dastrinken/clanms/blob/main/ressources/documentation/Install2.png)

### 3. Einstellungen Homepage

Hier kannst du erste Grundeinstellungen der Homepage angeben. Das beinhaltet deinen persönlichen Administrator-Login, auf den du auf jeden Fall aufpassen solltest, notiere dir die eingegebenen Zugangsdaten. Diesen Account solltest du niemals löschen oder derart Verändern, dass dir ein Zugang zur Seite nicht mehr möglich ist. Außerdem kannst du hier bereits den Titel der Seite anpassen.

![Schritt 3 - Einstellungen](https://github.com/dastrinken/clanms/blob/main/ressources/documentation/Install3.png)

### 4. Systemcheck

**Achtung** An dieser Stelle noch einmal der Hinweis: Nach jetzigem Stand (15.04.2022) gibt es Probleme mit dem Setzen von Dateiberechtigungen. Stelle sicher, dass die Datei ./system/db_settings.php mit den Anfangs beschriebenen Rechten versehen ist, bevor du hier fortfährst!

Hier siehst du, ob die Installationsvoraussetzungen getroffen wurden. Das beinhaltet den Datenbankzugang (solltest du hier eine Warnung sehen, dann solltest du deine Datenbank und/oder die Zugangsdaten noch einmal prüfen bzw. abändern. Wenn es genau so aussieht wie auf folgendem Screenshot, dann kannst du bedenkenlos fortfahren.

![Schritt 4 - Systemcheck](https://github.com/dastrinken/clanms/blob/main/ressources/documentation/Install4.png)

### 5. Abschluss der Installation

In diesem Schritt siehst du, ob alles geklappt hat oder nicht. Die roten Fehlermeldungen enthalten zusätzlich Hinweise zur Fehlerbehebung, sollte etwas schief gegangen sein. 

![Schritt 5 - Abschluss](https://github.com/dastrinken/clanms/blob/main/ressources/documentation/Install5.png)

Wenn alles geklappt hat, klicke einfach auf den Link, der zu deiner Homepage führt. Das System sollte nun voll Funktionsfähig eingerichtet sein, dort kannst du dich mit deinem eben erstellten Adminaccount einloggen und loslegen. Viel Spaß!