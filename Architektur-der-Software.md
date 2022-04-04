# Überblick und Beschreibung
ClanMS ist ein Content-Management-System für Spielergemeinschaften jeglicher Art. 
Nachfolgendes Dokument soll einen Überblick über das gesamte System und auch jedes individuelle Modul bieten.

## 1. Einführung und Ziele

### 1.1 Aufgabenstellung

**Was ist Clan MS?**
- Clan MS ist ein Content Management System zur gemeinschaftlichen Erstellung, Bearbeitung, Organisation und Darstellung digitaler Inhalte auf einer Webseite im Interesse von Spielergemeinschaften wie Clans und Gilden.
- Es bietet die Möglichkeit, unterschiedlichen Webseitenbesuchern und Nutzern unterschiedliche Rollen und Verantwortungen zu vergeben.
- Ziel des Systems ist es, der Spielergemeinschaft die Möglichkeit zu bieten, eine Internetpräsenz nach heutigen Standards aufzubauen und zu verwalten.
- Das System kann auch als kontextunabhängiges CMS genutzt werden.

**Wesentliche Features:**
- Neue Nutzer haben die Möglichkeit, sich über die Spielergemeinschaft zu informieren, sich zu registrieren und Teil des Clans/der Gilde zu werden.
- Wiederkehrende Nutzer bzw. Mitglieder können sich einloggen, ihr Profilbild ändern, sich untereinander im Chat austauschen, Inhalte wie Bilder und Kommentare erstellen und hochladen sowie sich für anstehende Events anmeldenn.
- Der Admin kann zusätzlich zu den Features der Mitglieder Seiteninhalte wie FAQ, Bildergalerien, Newsbeiträge, Events und About us hinzufügen, bearbeiten oder löschen, sowie die Rechte der einzelnen Mitglieder verwalten, Mitglieder als Moderatoren zu ernennen oder einzelne Mitglieder bannen.


### 1.2 Qualitätsziele

| Qualitätsziel          |        Motivation und Erläuterung                                                                            |
|:----------------------:|:------------------------------------------------------------------------------------------------------------:|
| Resposive Web Design   | Die Webseite soll auf möglichst allen Endgeräten problemlos und überschaubar dargestellt werden, dafür muss das Layout und Design jederzeit anpassbar sein.                                                                           |
| Einfache Bedienung/Funktionalität   | Da Clan MS von jeder beliebigen Person ohne jegliche Vorkenntnisse bedient werden können soll, ist eine selbst erklärende GUI des Adminbereichs sowie eine einfache Aufsetzung des Systems unter Verwendung von robusten und bewährten Technologien notwendig |
| Sicherheit  | Authentifizierung beim Login Vorgang, damit  nur Berechtigte Nutzer Zugang zu bestimmten Features/zum Admin-GUI haben                                                                                                                    |
| Kompatibilität | Das System soll auf jedem möglichen Webserver möglichst effizient laufen |
| Nutzerinteraktion | Um Besuchern einen Anreiz zur Registrierung zu geben, erhalten eingeloggte Mitglieder mehr Funktionen als Gäste, einschließlich sich untereinander im Chat oder in Form von Kommentaren auszutauschen, Inhalte wie Bilder hochzuladen, Kommentare schreiben, sich für Events anzumelden und ihre Profile zu bearbeiten.                                                                                                                         |


### 1.2 Stakeholder

| Wer?          |        Interesse, Bezug                                                                            |
|:----------------------:|:------------------------------------------------------------------------------------------------------------:|
| Das Projektteam | Das Team benötigt ein Projekt für das Modul Swep und hat ein hohes Interesse daran, ein voll umfängliches, Bug-freies CMS für potentielle Nutzer zu entwickeln, um das Modul zu bestehen. | 
| THM | Möchte eine eigenständig entwickelte Software eines Teams aus Studenten, um ihren Lernerfolg zu beurteilen und benoten. |
| Potentielle Nutzer | Sind Interessenten, die selbst eine Spielergemeinschaft gründen möchten und dafür eine Webseite mit Admin Bereich ohne Entwicklungskenntnissen erstellen wollen. Nutzer die einer bereits vorhandenen Spielergemeinschaft beitreten möchten und Besucher, die sich für Spielergemeinschaften interessieren, aber nicht (oder noch nicht) beitreten möchten. |


## 2. Randbedingungen

### 2.1 Technische Randbedingungen


| Randbedingungen | Erläuterungen, Hintergrund |
|:----------------------:|:------------------------------------------------------------------------------------------------------------:|
| Moderate und unterschiedliche Hardware Ausstattung | Das Team besitzt unterschiedliche Geräte (PC’s und Laptops), auf denen Clan MS entwickelt wird |
| Unterschiedliche Betriebssoftware | Die Teammitglieder arbeiten mit unterschiedlicher Betriebssoftware, von Linux über Windows bis hin zu macOS |
| Implementierung in php und Javascript | Für die Webseite werden neben HTML und CSS hauptsächlich php in der Version 7.0 und, wo benötigt, Javascript eingesetzt |
| Bootstrap | Um sich viel Arbeit für das Design zu sparen, hat sich das Team für die Integrierung von Bootstrap entschieden | 

### 2.2 Organisatorische Randbedingungen

**Team:**
- Armin Prinz
- Silas Waldschmidt
- Irina Imranov
- Sven Kwiatkowski
- Rayan Ahmed Bhatti
- Angela Rutkowski 

**Zeitplan:**
- Ideenerstellung sowie Projektfindung für Clan MS im Dezember 2021
- Rücksprache mit Carsten Lucke, sowie Prototypen des Designs Ende Januar 2022
- Erster Sprint Anfang Februar
- Erster Prototyp für die Installation Ende Februar
- fertiger Kalender und GUI für den Adminbereich, sowie erste Ideen einer Gallerie im März
- Projektabgabe geplant für den 17.04.2022

**Vorgehensmodell:**
- Agile Entwicklung nach dem Scrum Modell, beginnend mit einem Brainstorming der Teammitglieder
- Formulierung der Anforderungen in Form von User Stories und herunter brechen von Teilaufgaben in 2-wöchentlichen Sprints
- Am Ende jedes Sprints folgt ein Sprint Review und Sprint Backlog
- Zur Dokumentation kommt die arc42 Vorlage inklusive Gliederung zum Einsatz

**Entwicklungswerkzeuge:**
- Datenaustausch über Github bzw. Github Desktop
- Implementierung in Visual Studio Code
- Design inklusive Integrierung von Bootstrap.

**Testwerkzeuge und Prozesse:**
- Zum Testen werden die Seiteninhalte mit unterschiedlichen Browsern und unterschiedlichen Endgeräten manuell aufgerufen, sämtliche Funktionen im Admin-Gui und der Seite aus Sicht von verschiedenen Nutzern getestet.

**Veröffentlichung als Open Source:**
- Die Software wird Interessenten online als open Source zum Download zur Verfügung gestellt, gehostet über GitHub https://github.com/dastrinken/clanms 

### 2.3 Konventionen 

| Konvention | Erläuterung, Hintergrund |
|:----------------------:|:------------------------------------------------------------------------------------------------------------:|
| Architekturdokumentation | Gliederung nach dem deutschen arc-42 Template in der Version 6.0 |
| Sprache (Deutsch vs Englisch) | Der Code, einschließlich Variablennamen, ID-tags und Attribute wird auf Englisch angepasst, Kommentare können sowohl auf Deutsch als auch auf Englisch formuliert sein. |


# 3. Kontextabgrenzungen

Dieser Abschnitt befasst sich mit dem Umfeld des Systems, aufgeführt wird dabei sowohl der fachliche (Benutzer / Akteure) als auch der technische Kontext (Systeme / Schnittstellen).

### 3.1 Fachlicher Kontext

**Spielerinteressenbezogene Inhalte:**
- Das System wird nach der Installation als Webseite auf einem Webserver aufgesetzt und enthält sämtliche für Spielergemeinschaften relevante Inhalte, einschließlich einem Kalender für Gaming Events oder Conventions, Blogeinträge für die Seitenbetreiber, eine About us Seite, FAQ, Verlinkungen zur eigenen Social Media Präsenz nach Bedarf, die Möglichkeit, den Clan oder die Gilde durch eine Registrierfunktion vergrößern zu lassen und sich untereinander in einem Chat auszutauschen.
- Unterschiedliche Webseitenbesucher haben unterschiedliche Rechte.

**Admin**
- Der Admin setzt die Webseite auf einem Webserver auf und hat alle verfügbaren Rechte, inklusive Zugriff auf das Admin-GUI. Er kann Mitgliedern die Rolle von Moderatoren zuweisen. Der Admin kann sich die eigenen Rechte nicht entziehen und auch niemand anderen als Admin ernennen.

**Gast**
- Ein Gast ist ein Besucher ohne Account und hat die wenigsten Rechte. Abgesehen von der Möglichkeit, sich zu registrieren, hat er ausschließlich Leserechte.

**Registrierter User**
- Registrierte Besucher besitzen neben Leserechten noch ein Profil mit eigenem Profilbild und können Kommentare unter Newsbeiträgen und Bildern verfassen.

**Mitglied**
- Mitglieder sind bereits registrierte und eingeloggte Besucher, die vom Admin als Mitglied des Clans oder der Gilde ernannt werden. Sie besitzen ein eigenes Profil mit Profilbild, welches sie löschen oder ändern können. Zusätzlich zu den Rechten von registrierten Benutzern können sie sich für Events anmelden.

**Moderator**
- Moderatoren besitzen die gleichen Rechte wie Mitglieder. Zusätzlich können sie Kommentare von Mitgliedern ändern und löschen, sowie eigene Newsbeiträge und Galerien erstellen, eigene Bilder hochladen und verwalten. Moderatoren haben die Aufgabe, Kommentare und Bilder von allen Nutzern zu überprüfen und freizuschalten, ändern oder löschen.


### 3.2 Technischer Kontext

**Datenbank**
- Für sämtliche Seiteninhalte und Daten, sowie Profile und Profilbilder für registrierte User wird eine Datenbank an die Webseite angebunden, in der über das Admin-Gui sämtliche Inhalte verwaltet werden können.

**Bootstrap**
- Bootstrap wird als CSS Datei für das Design integriert

**Admin-GUI**
- Das Admin-GUI ist eine ausschließlich für den Admin angefertigte Benutzeroberfläche, mit der der Admin sämtliche Seiteninhalte auf vereinfachte Weise ohne jegliche Programmier- oder HTML und CSS Kenntnisse verwalten kann. Das Admin GUI ändert die Daten in der Datenbank.



## UML - Kontextdiagramm und Beschreibung

![ClanMS - UML Systemkontext](http://87.106.169.186/images/ClanMS-Systemkontext.jpg)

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
![UML - Use Case Homepage](https://github.com/dastrinken/clanms/blob/main/ressources/documentation/usecase_homepage.jpg)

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
![UML - Aktivitätsdiagramm Login und Registrieren](https://github.com/dastrinken/clanms/blob/main/ressources/documentation/ClanMS-Login%20-%20Aktivit%C3%A4tsdiagramm.jpg)

### Zustandsdiagramm
Folgendes Modell beschreibt die jeweiligen Systemzustände im Laufe des Login-Vorgangs:
![UML - Zustandsdiagramm Login-System](https://github.com/dastrinken/clanms/blob/main/ressources/documentation/ClanMS-UML%20-%20Login_Zustand.jpg)