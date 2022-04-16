Das nachfolgende Dokument enthält die gesammelten Informationen zur Systemspezifikation. Es bietet einen Einblick in die Vorgehensweise der Projektleitung und des Teams, es sind die Product-Backlogs mit den entsprechenden Userstories aufgeführt und ausformuliert. Da das Projekt in agiler Vorgehensweise durchgeführt wurde, ist hier kein "klassisches" Lasten- oder Pflichtenheft zu finden.

Die Userstories selbst wurden jeweils mit dem gesamten Team erarbeitet und anschließend eingepflegt, priorisiert und im Laufe der einzelnen Sprints (größtenteils) Umgesetzt. Zwischen jedem Sprint wurden die einzelnen Punkte neu bewertet und neu Priorisiert. Als unterstützendes Werkzeug zur Organisation und Planung wurde [KanBoard](https://kanboard.org/) eingesetzt. Anzumerken ist, dass nicht alle Funktionen, die als User Stories ermittelt wurden es auch in die Entwicklung geschafft haben, andere, obwohl in Entwicklung, zum jetzigen Stand (16.04.2022) nicht fertig gestellt sind (z.B. Welcome, FAQ, Impressum).

# 1. Erstes Product Backlog (vor Entwicklungsstart 31. Januar bis 6. Februar)
Zu beginn des Projektes wurden im Laufe eines Workshops Ideen gesammelt, welche Userstories relevant wären und diese in ein erstes Product Backlog eingepflegt.
 
Idee Projektname: **ClanMS** 

|Nr.| Akteur            |        User Story                                                                                              |
|:--:|-----------------|------------------------------------------------------------------------------------------------------------|
|1| Besucher | Als Besucher möchte ich eine Homepage der Gilde oder des Clans sehen können                                           |
|2| Besucher | Als Besucher möchte ich Informationen über die Gilde/Clan abrufen können                                              |
|3| Besucher | Als Besucher möchte ich, dass die Seitenbetreiber sich an die DSGVO halten (Cookies, Datenschutzbestimmungen usw.)    |
|4| Besucher | Als Besucher möchte ich alle relevanten Kanäle (zB. Twitch, Youtube) des Clans / der Gilde angezeigt bekommen|
|5| Besucher | Als Besucher möchte ich alle relevanten Termine (Anstehende Events, Streams o.ä.) sehen können (Kalender/Infobox/News)|
|6| Besucher | Als Besucher möchte ich einen Dark Mode einschalten können|
|7| Besucher | Als Besucher  möchte ich Kommentare unter Beiträgen posten können|
|8| Besucher | Als Besucher möchte ich die Seite durchsuchen können|
|9| Nutzer | Als Nutzer möchte ich einem Clan/Gilde beitreten(?)
|10| Nutzer | Als Nutzer möchte ich mich im System mit Nutzername und Passwort anmelden.
|11| Nutzer | Als Nutzer möchte ich meine Anmeldeinformationen (passwort, email) ändern können.
|12| Nutzer | Als Nutzer möchte ich mich im Forum registrieren können
|13| Nutzer | Als Nutzer möchte ich ein Profilbild auswählen können
|14| Nutzer | Als Nutzer möchte ich mein Nutzerkonto endgültig Löschen können
|15| Nutzer | Als Nutzer möchte ich mein Profil gestalten können (Statistiken zu gespielten Spielen o.ä.).
|16| Nutzer | Als Nutzer möchte ich bestimmen können was andere Nutzer von meinem Profil sehen
|17| Nutzer | Als Nutzer möchte ich Kommentare unter Beiträgen posten können.
|18| Mitglied | Als Mitglied möchte ich mich zu Events im Kalender eintragen können.
|19| Mitglied | Als Mitglied möchte ich einem (weiteren) Clan/Gilde beitreten(?)
|20| Mitglied | Als Mitglied möchte ich Kommentare unter Beiträgen posten können, diese müssen nicht mehr überprüft werden.
|21| Mitglied | Als Mitglied möchte ich Bilder in die Wiki- Galerie hochladen.
|22| Mitglied | Als Mitglied möchte ich, dass mein Mitgliedsstatus im Profil erkennbar ist.
|23| Moderator | Als Moderator möchte ich Events im Kalender eintragen können.
|24| Moderator | Als Moderator möchte ich Newsbeiträge erstellen können.
|25| Moderator | Als Moderator möchte ich Uploads von nicht-mitgliedern vor Veröffentlichung überprüfen können.
|26| Moderator | Als Moderator möchte ich registrierte Mitglieder automatisiert per E-Mail über wichtige Sachen / Änderungen informieren können.
|27| Administrator | Als Administrator möchte ich verschiedene (Unter-)Seiten erstellen können.
|28| Administrator | Als Administrator möchte ich am Layout / Design der Webseite etwas ändern können. -> Homepage Modular aufbauen (Header, Footer, Infoboxen, Content usw. sollen einzeln und unabhängig voneinander ausgetauscht und angepasst werden können)|
|29| Administrator | Als Administrator möchte ich meinen Nutzern verschiedene Custom Layouts zur Auswahl bieten können.
|30| Administrator | Als Administrator möchte ich die offiziellen Kanäle (News, Feeds, etc.) des jeweiligen Spiels bei Bedarf einbinden können.
|31| Administrator | Als Administrator möchte ich Neue Einträge und Artikel in der Wiki erstellen (Inklusive Bilder).
|32| Administrator | Als Administrator möchte ich Kategorien und Gruppierungen / Unterseiten in der Galerie erstellen und verwalten können.
|33| Administrator | Als Administrator möchte ich Nutzern Rollen zuweisen und deren Rechte verwalten können.
|34| Administrator | Als Administrator möchte ich Die Möglichkeit haben Nutzer zu bannen (für bestimmte Zeit oder permanent)
|35| Administrator | Als Administrator möchte ich alle Nutzer automatisiert per E-Mail über wichtige Dinge und Änderungen informieren können.
|36| Administrator | (?)Als Administrator möchte ich Belohnungen(Auszeichnungen) für Benutzer anlegen und verteilen.
|37| Administrator | Als Administrator möchte ich das System weitestgehend automatisiert installieren können.

# 2. Backlogs (während der Entwicklung)

Alle User Stories sind nach den Kriterien Priorität und Komplexität bewertet.  
Die Priorität wird als ein Wert zwischen 0 und 3 bestimmt, je höher der Wert desto höher die Priorität.  
Komplexität beschreibt die Story Points, die für jeder User Story vergeben wurde, je höher der Wert desto höher die Komplexität. 

## 2.1 Backlog 1. Sprint (7. Februar bis 20. Februar)

Der Fokus des 1. Sprints war es, die Grundlage des Projektes zu legen und erste Ideen und Konzepte für Bestandteile des CMS zu erstellen.  
   
Zitat Sprint Planning Meeting:  
> Im ersten Sprint wollen wir eine besuchbare Homepage auf unserer Testinstanz veröffentlichen mit einem funktionierenden Registrier- und Login-System, welche wir am Ende des Sprints demonstrieren wollen.
 

| Nr | User Story | Komplexität | Priorität
|:--:|:-------------------------------------------------------------------------------:|:---------:|:---------:|
| 1.1 |Erste Layout und GUI-Entwürfe erstellen| 1 | 3 |
| 1.2 |Dateisystem (vorläufig) anlegen| 1 | 3 |
| 1.3 |Datenbank vorbereiten und einrichten (Grundeinstellung, Benutzer anlegen)| 2 | 3 |
| 1.4 |Wikipages auf github ausfüllen| 1 | 1 |
| 1.5 |Sichtbare Homepage (Als Besucher möchte ich die Homepage der Gilde / des Clans besuchen können.)| 2 | 3 |
| 1.6 |Log-In System: Registrieren (Als Besucher der Webseite möchte ich die Möglichkeit haben ein Benutzerkonto zu registrieren.) | 5 | 3 |
| 1.7 |Alpha Version eines Adminbereichs? (Als Admin möchte ich einen eigenen Bereich zur Verfügung haben um die Seite zu verwalten.) | 2 | 1 |

### 2.1.1 User Stories ausformuliert 1. Sprint


#### Erste Layout und GUI-Entwürfe erstellen  

Zu Beginn sollen verschiedene Layout und GUI-Entwürfe erstellt und diskutiert werden, um die Ästhetik des Projekts besser zu greifen. 



#### Dateisystem (vorläufig) anlegen 

Ein vorläufiges Dateisystem soll angelegt werden, um die dem Projekt unterliegende Struktur zu definieren

#### Sichtbare Homepage

User Story: Als Besucher möchte ich die Homepage der Gilde / des Clans besuchen können.  
  
Auf Basis der Layout- und GUI-Entwürfe soll ein erster sichtbarer Prototyp der Homepage erstellt werden

#### Datenbank 

Die dem System unterliegende Datenbank soll modelliert, vorbereitet und eingerichtet werden.  
  
Teilaufgaben:
* Datenbankmodell anlegen
* Datenbanknutzer mit Passwort in MariaDB anlegen
* dbsettings.php anlegen

#### Log-In System: Registrieren
User Story: Als Besucher der Webseite möchte ich die Möglichkeit haben ein Benutzerkonto zu registrieren.  
 
Als erste funktionale Anforderung soll dem Besucher ermöglicht werden, sich auf der Seite zu registrieren  
    
Teilaufgaben:  
* Formular erstellen (funktional)
* Formular erstellen (design)
* Formular in CMS einbinden

#### Alpha Version eines Adminbereichs

Es soll die Grundlage eines Adminbereichs gelegt werden, also Design Entwürfe erstellen und als HTML umsetzen.

#### Überblick Kanboard des 1. Sprints
![Kanboard 1. Sprint](https://github.com/dastrinken/clanms/blob/main/ressources/documentation/1.Sprint.png)

## 2.2 Backlog 2. Sprint (21. Februar bis 6. März)

Der Fokus des 2. Sprints war es auf die Grundlagen aus dem 1. Sprint auf zu bauen und die ersten CMS-spezifischen Funktionalitäten in das System einzupflegen. Spezifischer Fokus war die Profilseite und das Verwalten von Nutzerdaten  
 
Zitat Sprint Planning Meeting:  
>Ziel dieses Sprints ist es, ein funktionierendes Login-System mit rudimentärer Account- und Profilverwaltung zu entwickeln.

| Nr | User Story | Komplexität | Priorität
|:--:|-------------------------------------------------------------------------------|:---------:|:---------:|
|2.1 |Design: Platzierung Kalender (Wo platzieren wir den Kalender? Gibt es eine Miniaturansicht auf der Landingpage? Können wir das responsive lösen?) | 1 | 1 |
| 2.2 | Kalender: Prototyp erstellen (Als Besucher der Seite möchte ich einen Kalender sehen können. (Später mit Events, Terminen etc.)) | 2 | 1 |
| 2.3 | Log-In System: Anmelden (Als Nutzer möchte ich mich im System mit Nutzername und Passwort anmelden.) | 2 | 2 |
| 2.4 | Ändern von Anmeldeinformationen (Als Nutzer möchte ich meine Anmeldeinformationen (passwort, email) ändern können.) | 2 | 1 |
| 2.5 | Gespeicherte Nutzerdaten und eigenes Konto komplett löschen. (Als Nutzer möchte ich mein Nutzerkonto und alle damit verbundenen Daten endgültig Löschen können.) | 2 | 2 |
| 2.6 | Login-System: Benutzerprofilseite (Wenn Login funktioniert, sollte der Benutzer eine eigene Seite für Profileinstellungen etc. haben.) | 2 | 1 |
| 2.7 | Profilbild für den eigenen Account festlegen. (Als Nutzer möchte ich ein Profilbild auswählen können.) | 3 | 1 |
| 2.8 | Prototyp: Automatisierte Installation des gesamten CMS (Als Administrator möchte ich das System weitestgehend automatisiert installieren können.) | 4 | 2 |
| 2.9 | Dokumentation schreiben | 2 | 3 |

### 2.2.1 User Stories ausformuliert 2. Sprint

#### Design Platzierung Kalender

Es sollen Design-Entwürfe und Ideen für den Kalender erstellt und diskutiert werden.

#### Kalender: Prototyp erstellen

User Story: Als Besucher der Seite möchte ich einen Kalender sehen können. (Später mit Events, Terminen etc.) 
  
Basierend aus den Entwürfen und Ideen, für den Kalender, soll ein erster Prototyp des Kalenders erstellt werden.

#### Log-In System: Anmelden

User Story: Als Nutzer möchte ich mich im System mit Nutzername und Passwort anmelden.  
   
Das Log-In System soll durch eine Anmeldefunktion erweitert werden  
 
Teilaufgaben:
* Formular erstellen (funktional)
* Formular erstellen (Design)
* Formular in CMS einbinden 

#### Ändern von Anmeldeinformationen

User Story: Als Nutzer möchte ich meine Anmeldeinformationen (passwort, email) ändern können.  
 
Die Anmeldedaten des Nutzers sollen, über ein Formular, in seinem User-HUB (Profilseite) änderbar sein  
  
Teilaufgaben:  
* Formular erstellen (funktional)
* Formular erstellen (Design)

#### Gespeicherte Nutzerdaten und eigenes Konto komplett löschen.

User Story: Als Nutzer möchte ich mein Nutzerkonto und alle damit verbundenen Daten endgültig Löschen können.  
 
Der Nutzer soll die Möglichkeit haben, ebenfalls in seinem User-HUB(Profilseite), sein Nutzerkonto und alle damit verbundenen Daten, aus der Datenbank zu löschen  
 
Teilaufgaben: 
* Funktion im User Dashboard anlegen
* Sicherheitsüberprüfung (Dialog): Passwort erneut eingeben + Popup oder ähnliches "Sind sie sich sicher...?"

#### Profilbild für den eigenen Account festlegen.

User Story: Als Nutzer möchte ich ein Profilbild auswählen können  
 
Es soll dem Nutzer ermöglicht werden ein eigenes Profilbild zu wählen und hochzuladen. Dieses soll in der Datenbank gespeichert werden und entsprechend auf der Seite angezeigt werden können  
 
Teilaufgaben:
* Formular um Datenupload erweitern
* Funktionen für Upload und Bildkodierung
* Profilseite um Profilbild erweitern

#### Prototyp: Automatisierte Installation des gesamten CMS

User Story: Als Administrator möchte ich das System weitestgehend automatisiert installieren können.  
 
Es sollen erste Ideen gesammelt werden und Konzepte erstellt werden, wie sich eine automatisierte Installation des CMS umsetzen lassen würde und ein Prototyp des Ablaufs erstellt werden.  
 
Teilaufgaben: 
* Ablaufmodell erstellen
* Dateien und Ordner erstellen
* Prototyp Formulare anlegen 


#### Überblick Kanboard 2. Sprint
![Kanboard 2. Sprint](https://github.com/dastrinken/clanms/blob/main/ressources/documentation/2.Sprint.PNG)

## 2.3 Backlog 3. Sprint (7. März bis 20. März)

Ziel des 3. Sprints ist es das System um grundliegende CMS Funktionen, wie das Erstellen und Verwalten von Beiträgen, zu erweitern.  
 
Zitat Sprint Planning Meeting:  
 
> Ziel des 3. Sprints ist es, dem Titel "CMS" gerecht zu werden, in dem wir am Ende des Sprints tatsächlich so viel eigenen Content wie möglich verwalten können.  

 
| Nr | User Story | Komplexität | Priorität
|:--:|-------------------------------------------------------------------------------|:---------:|:---------:|
| 3.1 | Bildergalerie (Als Mitglied möchte ich Screenshots / Bilder in eine Galerie hochladen können.) | 3 | 2 |
| 3.2 | Newsbeiträge erstellen (Als Moderator oder Organisator möchte ich Newsbeiträge verfassen und veröffentlichen können.) | 4 | 3 |
| 3.3 | Erweiterung der Kalenderfunktion: Events eintragen und bearbeiten. (Als Moderator möchte ich Events im Kalender eintragen können.) | 4 | 3 |
| 3.4 | Rollen- und Rechteverwaltung der registrierten Nutzer. | 2 | 2 |
| 3.5 | Sicherheit: Möglichkeit Nutzerprofile zu löschen und zu bannen. | 2 | 1 |
| 3.6 | Dokumentation schreiben | 2 | 3 |

### 2.3.1 User Stories ausformuliert 3. Sprint
 
#### Bildergalerie 
User Story: Als Mitglied möchte ich Screenshots / Bilder in eine Galerie hochladen können.  

Es soll, nicht-funktional, die Grundlage für eine Bildergalerie erstellt werden.  
 
Teilaufgaben:  
* Design erstellen
* Layout erstellen
* Design umsetzen
* Bootstrap Cards und Carousel einbinden (und ineinander verschachteln) 

#### Newsbeiträge erstellen
User Story: Als Moderator oder Organisator möchte ich Newsbeiträge verfassen und veröffentlichen können.  
 
Der Admin-Bereich soll erweitert werden. Es soll ermöglicht werden, im Admin-Bereich, Newsbeiträge zu verfassen und zu veröffentlichen.
Für das Schreiben der Newsbeiträge soll ein Markdown Editor eingebunden werden.  
 
Teilaufgaben: 
* Admin-Bereich: Struktur erweitern
* Admin-Bereich: Formular zum Eingeben und Absenden von den wichtigsten Bestandteilen eines Artikels (header, content, author usw.)
* Frontend: Anzeige aller gespeicherten Artikel
* Frontend: Anzeige aller zu Artikel gehörenden Kommentare und Vorbereitung auf das Anlegen von Kommentaren (Button und Formular)
* Untersuchen welchen Markdown-Editor einbinden
* Markdown-Editor, Copyright Notice und Link zu Repository einbinden
* Testen: "richtige" Artikel schreiben, Formatierung testen und über CSS optimieren

#### Erweiterung der Kalenderfunktion: Events eintragen und bearbeiten.
User Story: Als Moderator möchte ich Events im Kalender eintragen können.  
 
Es soll die Möglichkeit geschaffen werden, Events in den Kalender einzutragen und im Admin-Bereich zu verwalten.  
 
Teilaufgaben 
* Admin-Bereich: Anzeige (Tabelle) aller aktuell eingetragenen Events. Überlegen welche Funktionalitäten benötigt werden (Bearbeiten, Löschen, eingeschränkte Anzeige der Events
* Admin-Bereich: Möglichkeit zur Erstellung eines neuen Events. (Fromular mit allen notwendigen Feldern) 
* Datenbank: Anlegen benötigter Tabellen, dem Datenmodell entsprechend
* Admin-Bereich: Möglichkeit bestehende Events zu bearbeiten/löschen

#### Rollen und Rechteverwaltung der registrierten Nutzer
User-Story: Als Administrator möchte ich Nutzern Rollen zuweisen und deren Rechte verwalten können. (hier nur Rollen zuweisen)  
 
Es soll ermöglicht werden, eine Liste aller Nutzer anzuzeigen und den Nutzern Nutzergruppen/Rollen zu zuweisen.  
 
Teilaufgaben: 
* Admin-Bereich: Anzeige aller registrierter Nutzer mit allen zugehörigen Infos (Nutzername, Mail, Aktivstatus, Gruppen, ...)
* Admin: Manuelles "Aktiv"-setzen einzelner Nutzer ermöglichen, falls bei Aktivierung etwas schief läuft
* Admin: Möglichkeit Nutzer eine Gruppe zu zuweisen

#### Sicherheit: Möglichkeit Nutzerprofile zu löschen und zu bannen.
User Story: Als Administrator möchte ich Die Möglichkeit haben Nutzer Nutzer manuell zu löschen.  
 
Der Administrator soll die Möglichkeit haben einzelne Nutzer manuell zu löschen.  
 
Teilaufgaben: 
* Funktion für das Löschen schreiben
* Funktion In Formular einarbeiten (Button, Dialog)  
 
#### Überblick Kanboard 3. Sprint
![Kanboard 3. Sprint](https://github.com/dastrinken/clanms/blob/main/ressources/documentation/3.Sprint.PNG)

## 2.4 Backlog 4. Sprint (21. März bis 3. April)
Das Ziel des 4. Sprints ist es die Content-Verwaltungs-Möglichkeiten zu erweitern und mehr Zeit für das Dokumentieren zu planen  
 
Zitat Sprint Planning Meeting: 
> Im 4. Sprint wollen wir unbedingt eine Dokumentation erstellen und noch mehr Content verwalten können!

| Nr | User Story | Komplexität | Priorität
|:--:|-------------------------------------------------------------------------------|:---------:|:---------:|
| 4.1 | Kalendersicht, Events (Als Besucher möchte ich alle relevanten Termine (Anstehende Events, Streams o.ä.) sehen können (Kalender/Infobox/News).) | 3 | 3 |
| 4.2 | Kalender erweitern um Anmeldefunktion für registrierte Mitglieder. (Als Mitglied möchte ich mich zu Events im Kalender eintragen können.) | 4 | 2 |
| 4.3 | Erweiterung des Profils: Mitgliedsstatus (Als Mitglied möchte ich, dass mein Mitgliedsstatus im Profil erkennbar ist.) |  1 | 0 |
| 4.4 | Gruppen-/ Rechtesystem (Als Administrator möchte ich individuelle Benutzergruppen erstellen und deren Rechte verwalten können.) | 6 | 3 |
| 4.5 | Dokumentation schreiben | 2 | 3 |

### 2.4.1 User Stories ausformuliert 4. Sprint

#### Kalendersicht, Events
User Story: Als Besucher möchte ich alle relevanten Termine (Anstehende Events, Streams o.ä.) sehen können (Kalender/Infobox/News).  
 
Die Funktionalität des Kalenders soll erweitert werden. Das nächstliegende Event soll neben dem Kalender angezeigt werden und eingetragene Events sollen im Kalender angezeigt werden und mit Funktionalität gefüllt werden.  
 
Teilaufgaben: 
* Erste Ansicht/Frontend: Kalender und das nächste anstehende Event, darunter Liste aller eingetragenen Events
* Liste der Events soll nicht endlos lang sein (Pagination?)
* Als angemeldeter Benutzer möchte ich auf einen Block sehen, wie ich mich für Events anmelden kann -> Prototyp für Event Anmeldungen
* Design vervollständigen: ggf. gestalterisch und strukturell überarbeiten
* Events im Kalender sichtbar machen (Farbliche Hinterlegung)
* Bei Click auf entsprechenden Kalendertag Standardansicht mit Eventinfo des geklickten Events ersetzen 

#### Kalender erweitern um Anmeldefunktion für registrierte Mitglieder 
User Story: Als Mitglied möchte ich mich zu Events im Kalender eintragen können.  
 
Es soll möglich gemacht werden, sich für Events anzumelden, diese Anmeldung in die Datenbank zu schreiben und eine Übersicht der Anmeldungen anzuzeigen.  
 
Teilaufgaben: 
* Anmeldungsdesign erstellen und umsetzen
* Funktionalität schreiben
* Darstellung einer Übersicht aller Anmeldungen als Liste 


#### Erweiterung des Profils: Mitgliedstatus

User Story: Als Mitglied möchte ich, dass mein Mitgliedsstatus im Profil erkennbar ist.

Aufgabe: User-Profil erweitern

#### Gruppen-/Rechtesystem
User Story: Als Administrator möchte ich individuelle Benutzergruppen erstellen und deren Rechte verwalten können.  
  
Es soll die Möglichkeit geschaffen werden, neue Benutzergruppen zu erstellen und die jeweiligen Berechtigungen pro Nutzergruppe zusetzen.
Dafür muss Rechtesystem erstellt und systemweit implementiert werden  
 
Teilaufgaben: 
* Admin: Neue Benutzergruppen erstellen
* Überlegen wie ein Rechtesystem umsetzbar ist
* Rechtesystem umsetzen (Datenbank)
* Rechtüberprüfung als Schranke bei allen bisherigen und zukünftigen Funktionalitäten einbauen
* Admin-Bereich: Übersicht des Rechtesystems und aller Berechtigungen pro Nutzergruppe
* Admin: Setzen der Berechtigungen pro Nutzergruppe

#### Übersicht Kanboard 4. Sprint
![Kanboard 4. Sprint](https://github.com/dastrinken/clanms/blob/main/ressources/documentation/4.Sprint.PNG)

## 2.5 Backlog 5. Sprint (4. April bis 17. April)
Ziel des 5. und letzten Sprints ist es die Dokumentation fertig zuschreiben, die automatisierte Installation umzusetzen, das Projekt final zu testen und Fehler zu beheben  
 
Zitat Sprint Planning Meeting:
>Im letzten Sprint liegt der Fokus auf dem Schreiben der Dokumentation sowie dem Testen der bisherigen Funktionen und entsprechender Fehlerbehebung.

| Nr | User Story | Komplexität | Priorität
|:--:|-------------------------------------------------------------------------------|:---------:|:---------:|
| 5.1 | Informationen über den Anbieter/Spielergemeinschaft (Als Besucher möchte ich Informationen über die Gilde/Clan abrufen können. Dazu soll ein erster Entwurf (wie es aussehen könnte) angelegt werden.) | 1 | 1 |
| 5.2 |Kommentarfunktion für registrierte Nutzer (Als Nutzer möchte ich Kommentare unter Beiträgen posten können. Diese müssen noch von einem Moderator/Administrator öffentlich geschaltet werden.) | 4 | 2 |
| 5.3 | Erweiterung der Kommentarfunktion (Kommentare von Mitgliedern bedürfen keiner weiteren Prüfung durch Moderator / Administrator vor der veröffentlichung.) | 2 | 2 |
| 5.4 | Möglichkeit zur Verwaltung von Nutzerbeiträgen (Als Moderator möchte ich Uploads und Kommentare von nicht-mitgliedern vor Veröffentlichung überprüfen können.) | 2 | 1 |
| 5.5 | Verwaltung der Landingpage (Als Administrator möchte ich einen eigenen Willkommenstext für die Landingpage festlegen können.) | 1 | 2 |
| 5.6 | Verwaltung der Bildergalerie für Mitglieder. (Als Administrator möchte ich Kategorien und Gruppierungen / Unterseiten in der Galerie erstellen und verwalten können.) | 3 | 1 |
| 5.7 | Eventanmeldungen verwalten | 4 | 1 |
| 5.8 | Automatisierte Installation des Systems | 4 | 2 |
| 5.9 | Dokumentation schreiben | 2 | 3 |

### 2.5.1 User Stories ausformuliert 5. Sprint

#### Informationen über den Anbieter/Spielergemeinschaft  

User Story: Als Besucher möchte ich Informationen über die Gilde/Clan abrufen können.  
 
Es soll eine About You Page erstellt werden, die Informationen über die Gilde/ den Clan enthält

Aufgabe: Eine einfache HTML-Page gestalten und mit Inhalten füllen (gedacht als Veranschaulichung)

#### Kommentarfunktion für registrierte Nutzer
User Story: Als Nutzer möchte ich Kommentare unter Beiträgen posten können. Diese müssen noch von einem Moderator/Administrator öffentlich geschaltet werden.  
 
Es soll eine Kommentarfunktion für den Newsblog implementiert werden und das Rechtesystem dahingehend erweitert werden.  
 
Teilaufgaben: 
* Formular erstellen (Design)
* Formular erstellen (funktional)
* Übersicht der Kommentare erstellen
* Datenbank: Neue Einträge in Rechten pro Nutzergruppe
* Markdown-Editor integrieren

#### Erweiterung Kommentarfunktion
User Story: Kommentare von Mitgliedern bedürfen keiner weiteren Prüfung durch Moderator / Administrator vor der veröffentlichung.  
 
Im Rechtesystem sollen Ausnahmen für von Mitgliedern geschriebene Kommentare hinzugefügt werden

#### Verwaltung der Landingpage
User Story: Als Administrator möchte ich einen eigenen Willkommenstext für die Landingpage festlegen können.  
  
Es soll die Möglichkeit geschaffen werden, den Willkommenstext der Landingpage im Admin-Bereich zu bearbeiten  
 
Teilaufgaben: 
* Formular erstellen (Design)
* Formular erstellen (Funktional)
* Datenbank ergänzen 
* Formular in Admin-Bereich einbinden
* Auf Landingpage Willkommenstext aus Datenbank auslesen

#### Verwaltung der Bildergalerie für Mitglieder
User Story: Als Administrator möchte ich Kategorien und Gruppierungen / Unterseiten in der Galerie erstellen und verwalten können.  
 
Die Bildergalerie soll mit Funktionalität gefüllt werden, im Admin-Bereich verwaltet werden können und sinnvoll auf der Seite integriert werden
 
Teilaufgaben: 
* Datenbank: Modellierung des Moduls mit allen Bestandteilen
* Datenbank: Anlegen der Tabellen nach angefertigtem Modell
* Frontend: Galerie sinnvoll integrieren
* Backend: Verwaltung der Galerien
* Backend: Möglichkeit pro Galerie Bilder hochzuladen und zu löschen  
 
#### Eventanmeldungen verwalten 
User Story: Als Administrator/Moderator möchte ich Eventanmeldungen verwalten können.  
 
Es soll möglich sein, pro Event eine Übersicht aller Anmeldungen anzuzeigen und einzelne Anmeldungen manuell zu löschen 
 
Teilaufgaben: 
* Anmeldungen in Eventübersicht integrieren
* Übersicht aller Anmeldungen pro Event als Tabelle
* Löschen Funktionalität

#### Kommentare verwalten
User Story: Als Administrator/Moderator möchte ich Kommentare im Admin-Bereich verwalten können 
 
Es soll möglich sein, pro Blogeintrag eine Übersicht aller Kommentare anzuzeigen und einzelne Kommentare manuell zu löschen
 
Teilaufgaben:
* Kommentare in Blogübersicht integrieren
* Übersicht aller Kommentare pro Blogeintrag als Tabelle
* Löschen Funktionalität

#### Automatisierte Installation des Systems: 
User Story: Als Administrator möchte ich das System weitestgehend automatisiert installieren
 
Ziel ist es, dem Benutzer beim Einrichten von ClanMS so viel Arbeit wie nur möglich abzunehmen.

Teilaufgaben: 
* Layout umsetzen
* Formulare erstellen und einbinden
* Klasse Installer mit entsprechenden Methoden implementieren 
* Datenbank final aufräumen (Testdaten löschen und Demo-Daten einfügen) 

#### Übersicht Kanboard 5. Sprint
 
![Kanboard 5. Sprint](https://github.com/dastrinken/clanms/blob/main/ressources/documentation/5.Sprint.PNG)

## 3.   Rechte und Rollenkonzept
![image](https://github.com/dastrinken/clanms/blob/main/ressources/documentation/ClanMS-Usecase%20Homepage%20v2.jpg)
| **Bezeichnung Akteur** | **Beziehung** |                                               **Beschreibung**                                               |
|:------------------:|:----------------:|------------------------------------------------------------------------------------------------------------|
| Gast | Registrieren              | Nutzer hat die Möglichkeit, sich zu registrieren                                                           |
| Gast, registrierter User, Mitglied, Moderator, Admin | Inhalt     | Nutzer kann die Inhalte der Seite betrachten |
| Gast, registrierter User, Mitglied, Moderator, Admin | Design ändern | Nutzer haben die Möglichkeit, den Darkmode über einen Schieberegler ein- oder auszuschalten
| registrierter User, Mitglied, Moderator | Account löschen | Nutzer haben die Möglichkeit, ihren eigenen Account zu löschen. Der Admin Account kann nicht gelöscht werden. |
| registrierter User, Mitglied, Moderator, Admin | Profilbild hochladen | Jeder eingeloggte Benutzer (include) kann sein Profilbild ändern. |
| registrierter User, Mitglied, Moderator, Admin | Login / Logout | Jeder Benutzer mit einem gültigen Benutzeraccount in der Datenbank kann sich mit Name und Passwort an- und abmelden. Die Inputs werden mit der Datenbank verglichen und nach erfolgreicher Überprüfung werden Sessions für unterschiedliche Darstellungen gestartet (extends Inhalt). Nach erfolgreichem Logout werden die Sessions beendet (Session start, Session end) |
| registrierter User, Mitglied, Moderator, Admin | Kommentare schreiben | Jeder eingeloggte Benutzer (include) kann Kommentare unter Newsbeiträgen und Bildern schreiben  |                                                            |
| Mitglied, Moderator, Admin | Eventanmeldung | Nutzer kann sich für ein Event im Kalender anmelden, vorheriges Einloggen notwendig (include)              |                                                                   |
| Moderator, Admin | Bildergalerien erstellen / Bilder hochladen      | Der Nutzer kann eigene Galerien erstellen und Bilder hinzufügen |
| Moderator, Admin | Kommentare verwalten              | Nutzer kann Kommentare löschen, ändern und freischalten                                                          |
| Admin | Mitglieder löschen / bannen                  | Der Admin kann einzelne Benutzeraccounts in der Datenbank sperren oder komplett löschen.                                      |
| Admin | Newsbeiträge               | Der Admin kann neue Einträge im Blog schreiben                                                 |
|  Admin | Events erstellen               | Der Admin kann neue Events zum Kalender erstellen                                  |
|  Admin | Seiteninhalte ändern  | Der Admin kann Inhalte verfassen und bereitstellen. Dazu gehören neben Events und Newsbeiträgen auch der Begrüßungstext auf der Startseite, die About us Seite, die eine kurze Beschreibung der Spielergemeinschaft beinhalten soll, die FAQ, die der Admin selbst hinzufügen und beantworten kann, sowie Verlinkungen zu weiteren Social Media Kanälen der Spielergemeinschaft, die sich im Footer befinden                 |
| Admin | Rechte verwalten | Der Admin kann registrierten Benutzern unterschiedliche Rollen und Rechte zuweisen |

