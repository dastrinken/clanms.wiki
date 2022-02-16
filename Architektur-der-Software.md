# Überblick und Beschreibung
ClanMS ist ein Content-Management-System für Spielergemeinschaften jeglicher Art. 
Nachfolgendes Dokument soll einen Überblick über das gesamte System und auch jedes individuelle Modul bieten.

# Anforderungen und Ziele
Auf Grund der agilen Vorgehensweise des Teams werden Anforderungen meist als User Stories formuliert und in dieses Dokument übernommen.
Ziel des Systems ist es, der Spielergemeinschaft die Möglichkeit zu bieten eine Internetpräsenz nach heutigen Standards aufzubauen und zu verwalten. Das System kann auch als kontextunabhängiges CMS genutzt werden.

# Randbedingungen
Folgende in der Projektfindungsphase formulierte Randbedingungen waren entscheident:
1. Das System soll so einfach wie möglich aufzusetzen und zu bedienen sein (Verwendung von robusten und bewährten Technologien)
2. Das System soll auf jedem herkömmlichen Webserver möglichst effizient laufen
3. Layout und Design sollen jederzeit anpassbar sein

# Kontextabgrenzungen
Dieser Abschnitt befasst sich mit dem Umfeld des Systems, aufgeführt wird dabei sowohl der fachliche (Benutzer / Akteure) als auch der technische Kontext (Systeme / Schnittstellen).

## UML - Kontextdiagramm und Beschreibung

![ClanMS - UML Systemkontext](http://87.106.169.186/images/ClanMS-Systemkontext_2.jpg)

| Bezeichnung Akteur / System |                                                                             Beschreibung                                                                            |
|:---------------------------:|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| Besucher                    | Besucher fordert Homepage an und bekommt diese vom System geliefert.                                                                                                |
| Admin                       | Administratoren haben die Möglichkeit Änderungen am laufenden System vorzunehmen. Beispiel: Änderungen am Design, Module hinzufügen/entfernen, Datenbank verwalten. |
| Admin-GUI                   | Schnittstelle zwischen Administrator und System                                                                                                                     |
| Homepage                    | System bestehend aus einzelnen Teilmodulen.                                                                                                                         |
| Datenbank                   | Datenbanksystem zur Verwaltung von Nutzer- und Systemdaten.                                                                                                         |
| Bootstrap                   | Liefert Designinformationen, Layout und JavaScript-Komponenten.                                                                                                     |

# Lösungsstrategie

TODO: Abschnitt ausfüllen!

# Bausteinsicht - Module / Teilsysteme
## Homepage
![UML - Use Case Homepage](http://87.106.169.186/images/ClanMS-Use%20Case%20Homepage.jpg)

| **Bezeichnung Akteur - Beziehung** |                                               **Beschreibung**                                               |
|:----------------------------------:|:------------------------------------------------------------------------------------------------------------:|
| Besucher - Registrieren            | Nutzer hat die Möglichkeit sich zu registrieren.                                                             |
| Besucher - Einloggen               | Nutzer kann sich mit Name und Passwort anmelden.                                                             |
| Besucher - Anmeldung Kalenderevent | Nutzer kann sich für ein Event im Kalender anmelden, vorheriges Einloggen notwendig (include).               |
| Anmeldung - Kalender               | Anmeldung für ein Kalenderevent erweitert den Kalender um den Punkt "Anmeldung".                             |
| Besucher - Inhalt                  | Nutzer kann Inhalte der Seite betrachten.                                                                    |
| Besucher - Kommentare              | Je nach Inhalt (extends Inhalt) können Kommentare verfasst werden, vorheriges Einloggen notwendig (include). |
| Besucher - Design                  | Nutzer kann zwischen angebotenen Designs wählen.                                                             |
| Admin - Design                     | Admin kann Designs zur Verfügung stellen / vorschreiben und bearbeiten.                                      |
| Admin - Kalender                   | Admin kann den Kalender zur Verfügung stellen und Verwalten.                                                 |
| Admin - Kommentare                 | Admin kann Kommentare verfassen und verwalten (freischalten, löschen usw.)                                   |
| Admin - Inhalt                     | Admin kann Inhalte verfassen und bereitstellen.                                                              |


## Benutzerkonto: Registrieren und Login
### Anforderungen
Als Anforderung wurden folgende Userstories ermittelt:
1. Als Besucher der Webseite möchte ich die Möglichkeit haben ein Benutzerkonto zu registrieren.
2. Als Nutzer möchte ich mich im System mit Nutzername und Passwort anmelden.
3. Als Nutzer möchte ich meine Anmeldeinformationen (passwort, email) ändern können.
4. Als Nutzer möchte ich mein Nutzerkonto und alle damit verbundenen Daten endgültig Löschen können.

### Aktivitätsdiagramm
Basierend auf o.g. Userstories wurde folgendes UML-Aktivitätsdiagramm erstellt:
![UML - Aktivitätsdiagramm Login und Registrieren](http://87.106.169.186/images/ClanMS-UML%20-%20Login.jpg)