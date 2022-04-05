# Überblick und Beschreibung
ClanMS ist ein Content-Management-System für Spielergemeinschaften jeglicher Art. 
Nachfolgendes Dokument soll einen Überblick über das gesamte System und auch jedes individuelle Modul bieten.

## 1. Einführung und Ziele

### 1.1 Aufgabenstellung

**Was ist Clan MS?**
- Clan MS ist ein Content Management System zur gemeinschaftlichen Erstellung, Bearbeitung, Organisation und Darstellung digitaler Inhalte auf einer Webseite im Interesse von Spielergemeinschaften wie Clans und Gilden.
- Es bietet die Möglichkeit, unterschiedlichen Clients unterschiedliche Rollen und Verantwortungen zuzuweisen.
- Ziel des Systems ist es, der Spielergemeinschaft die Möglichkeit zu bieten, eine Internetpräsenz nach heutigen Standards aufzubauen und zu verwalten.
- Das System kann auch als kontextunabhängiges CMS genutzt werden.

**Anforderungen:**
- Als Anforderung wurden folgende Userstories ermittelt:
1. Als Besucher der Webseite möchte ich die Möglichkeit haben ein Benutzerkonto zu registrieren.
2. Als Nutzer möchte ich mich im System mit Nutzername und Passwort anmelden.
3. Als Nutzer möchte ich meine Anmeldeinformationen (Passwort, email) ändern können.
4. Als Nutzer möchte ich mein Nutzerkonto und alle damit verbundenen Daten endgültig löschen können.

**Wesentliche Features:**
- Neue Nutzer haben die Möglichkeit, sich über die Spielergemeinschaft zu informieren, sich zu registrieren und Teil des Clans/der Gilde zu werden.
- Wiederkehrende Nutzer bzw. Mitglieder können sich einloggen, ihr Profilbild ändern, Kommentare erstellen, sowie sich für anstehende Events anmelden.
- Der Admin kann zusätzlich zu den Funktionen der Mitglieder Seiteninhalte wie FAQ, Bildergalerien, Newsbeiträge, Events und About us erstellen oder ändern, sowie die Rechte der einzelnen Mitglieder verwalten oder einzelne Mitglieder bannen.


### 1.2 Qualitätsziele

| Qualitätsziel          |        Motivation und Erläuterung                                                                            |
|:----------------------:|:------------------------------------------------------------------------------------------------------------:|
| Responsive Web Design   | Die Webseite soll auf möglichst allen Endgeräten problemlos und überschaubar dargestellt werden, dafür muss das Layout und Design jederzeit flexibel sein.                                                                           |
| Einfache Bedienung/Funktionalität   | Da Clan MS von jeder beliebigen Person ohne jegliche Vorkenntnisse bedient werden können soll, ist eine selbst erklärendes GUI des Adminbereichs sowie eine einfache Aufsetzung des Systems unter Verwendung von robusten und bewährten Technologien notwendig |
| Sicherheit  | nur berechtigte Clients sollen Zugang zu bestimmten Features erhalten, zb soll nur der Admin Zugriff auf den Admin-Bereich bekommen, nur eingeloggte Clients sollen Kommentare erstellen dürfen etc.                                                                                                                 |
| Kompatibilität | Das System soll auf jedem Webserver möglichst effizient laufen |
| Nutzerinteraktion | Um Besuchern einen Anreiz zur Registrierung zu geben, erhalten eingeloggte Mitglieder mehr Funktionen als Gäste, zB Kommentare zu schreiben, ein Profilbild zu erstellen, etc.                                                                                                                        |


### 1.3 Stakeholder

| Wer?          |        Interesse, Bezug                                                                            |
|:----------------------:|:------------------------------------------------------------------------------------------------------------:|
| Das Projektteam | Das Team benötigt ein Projekt für das Modul SWEP und hat ein hohes Interesse daran, ein voll umfängliches, Bug-freies CMS für potentielle Nutzer zu entwickeln, um das Modul zu bestehen. | 
| THM | Möchte eine eigenständig entwickelte Software von den Studenten, die in Projektteams eingeteilt wurden, um ihren Lernerfolg als Team zu beurteilen und zu benoten. |
| Potentielle Nutzer | Sind Interessenten, die selbst eine Spielergemeinschaft gründen möchten und dafür eine Webseite mit Admin Bereich ohne Programmier-Vorkenntnissen erstellen wollen. Nutzer, die einer bereits vorhandenen Spielergemeinschaft beitreten möchten und Besucher, die sich für Spielergemeinschaften interessieren, aber nicht (oder noch nicht) beitreten möchten. |

## 2. Randbedingungen

### 2.1 Technische Randbedingungen


| Randbedingungen | Erläuterungen, Hintergrund |
|:----------------------:|:------------------------------------------------------------------------------------------------------------:|
| Moderate und unterschiedliche Hardware Ausstattung | Das Team besitzt unterschiedliche Geräte (PC’s und Laptops), auf denen Clan MS entwickelt wird |
| Unterschiedliche Betriebssoftware | Die Teammitglieder arbeiten mit unterschiedlicher Betriebssoftware, von Linux über Windows bis hin zu macOS |
| Implementierung in php und Javascript | Für die Webseite werden neben HTML und CSS hauptsächlich php in der Version 7.0 und, wo benötigt, Javascript eingesetzt |
| Bootstrap | Um sich viel Arbeit für das Layout und Design zu sparen, hat sich das Team für die Integrierung von Bootstrap entschieden | 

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
- fertiger Kalender und GUI für den Adminbereich, sowie erste Ideen einer Galerie im März
- letzte Besprechung und Feedback von Prof. Carsten Lucke am 6. April 2022
- Projektabgabe geplant für den 17.04.2022

**Herausforderungen:**
- unterschiedlicher Kenntnisstand in PHP und Javascript
- zeitliche Überschneidung mit Klausuren, Arbeit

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
- Zum Testen werden die Seiteninhalte mit unterschiedlichen Browsern und unterschiedlichen Endgeräten manuell aufgerufen, sämtliche Funktionen im Admin-GUI und der Seite aus Sicht der verschiedenen Rollen getestet.

**Veröffentlichung als Open Source:**
- Die Software wird Interessenten online als open Source zum Download zur Verfügung gestellt, gehostet über GitHub https://github.com/dastrinken/clanms 

### 2.3 Konventionen 

| Konvention | Erläuterung, Hintergrund |
|:----------------------:|:------------------------------------------------------------------------------------------------------------:|
| Architekturdokumentation | Gliederung nach dem deutschen arc-42 Template in der Version 6.0 |
| Anforderungen | Die Anforderungen werden entsprechend dem Scrum Modell als User Stories formuliert |
| Sprache (Deutsch vs Englisch) | Der Code, einschließlich Variablennamen, ID-tags und Attribute wird auf Englisch angepasst, Kommentare können sowohl auf Deutsch als auch auf Englisch formuliert sein. |


# 3. Kontextabgrenzungen

Dieser Abschnitt befasst sich mit dem Umfeld des Systems, aufgeführt wird dabei sowohl der fachliche (Benutzer / Akteure) als auch der technische Kontext (Systeme / Schnittstellen).

### 3.1 Fachlicher Kontext

**Spielerinteressenbezogene Inhalte:**
- Das CM System wird nach der Installation als Webseite auf einem Webserver aufgesetzt und enthält sämtliche für Spielergemeinschaften relevante Inhalte, einschließlich einem Kalender für Gaming Events oder Conventions, Blogeinträge für die Seitenbetreiber, eine About us Seite, FAQ, Verlinkungen zur eigenen Social Media Präsenz nach Bedarf und die Möglichkeit, den Clan oder die Gilde durch eine Registrierfunktion vergrößern zu lassen.
- Unterschiedliche Clients haben unterschiedliche Rechte.

**Admin**
- Der Admin setzt die Webseite auf einem Webserver auf und hat alle verfügbaren Rechte, inklusive Zugriff auf das Admin-GUI. Er kann Mitgliedern die Rolle von Moderatoren zuweisen. Der Admin kann sich die eigenen Rechte nicht entziehen und auch niemand anderen als Admin ernennen.

**Gast**
- Ein Gast ist ein Besucher ohne Account und hat die wenigsten Rechte. Abgesehen von der Möglichkeit, sich zu registrieren, hat er ausschließlich Leserechte.

**Registrierter User**
- Registrierte Benutzer besitzen neben Leserechten noch ein Profil mit eigenem Profilbild und können Kommentare verfassen.

**Mitglied**
- Mitglieder sind bereits registrierte und eingeloggte Besucher, die von dem Admin als Mitglied des Clans oder der Gilde ernannt werden. Sie besitzen ein eigenes Profil mit Profilbild, welches sie löschen oder ändern können. Zusätzlich zu den Rechten von registrierten Benutzern können sie sich für Events anmelden.

**Moderator**
- Moderatoren besitzen die gleichen Rechte wie Mitglieder. Zusätzlich können sie Kommentare von Mitgliedern ändern und löschen, sowie eigene Newsbeiträge und Galerien erstellen, eigene Bilder hochladen und verwalten. Moderatoren haben die Aufgabe, Kommentare und Bilder von allen Nutzern zu überprüfen und freizuschalten, ändern oder zu löschen.


### 3.2 Technischer Kontext

**Datenbank**
- Für sämtliche Seiteninhalte und Daten, sowie Profile und Profilbilder für registrierte User wird eine Datenbank an die Webseite angebunden, in der über das Admin-Gui sämtliche Inhalte verwaltet werden können.

**Bootstrap**
- Bootstrap wird als CSS Datei für das Design integriert

**Admin-GUI**
- Das Admin-GUI ist eine Schnittstelle zwischen dem Admin und der Datenbank, eine ausschließlich für den Admin angefertigte Benutzeroberfläche, mit der der Admin sämtliche Seiteninhalte auf vereinfachte Weise ohne jegliche Programmier- oder HTML und CSS Kenntnisse verwalten kann.

**Webserver**
- Das System muss auf einem Webserver installiert werden

# 4. Lösungsstrategie

### 4.1 Einstieg in die Lösungsstrategie


| Qualitätsziel          |        Ansätze in der Architektur                                                                            |
|:----------------------:|:------------------------------------------------------------------------------------------------------------:|
| Responsive Web Design   | Flexbox für Container und Items in CSS, Breakpoints für unterschiedliche Auflösungen, integriert durch Bootstrap  | 
| Einfache Bedienung/Funktionalität | Eine Admin-GUI mit welcher der Admin die Datenbank verwalten kann |
| Sicherheit  | Authentifizierung beim Login Vorgang, Datenabgleich mit der Datenbank   |                                                                                                              
| Kompatibilität | .. ... (System soll auf möglichst allen Webservern laufen)  |
| Nutzerinteraktion | Erstellung von Sessions in PHP für eingeloggte Nutzer, unterschiedliche Darstellungen für unterschiedliche Rollen                                                                                                                       |


### 4.2 Der Aufbau der Homepage


| Bezeichnung Akteur / System |                                                                             Beschreibung                                                                            |
|:---------------------------:|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| Besucher                    | Besucher fordert Homepage an und bekommt diese vom System geliefert.                                                                                                |
| Admin                       | Administratoren haben die Möglichkeit Änderungen am laufenden System vorzunehmen. Beispiel: Änderungen am Design, Module hinzufügen/entfernen, Datenbank verwalten. |
| Admin-GUI                   | Schnittstelle zwischen Administrator und System                                                                                                                     |
| Homepage                    | System bestehend aus einzelnen Teilmodulen.                                                                                                                         |
| Datenbank                   | Datenbanksystem zur Verwaltung von Nutzer- und Systemdaten.                                                                                                         |
| Bootstrap                   | Liefert Designinformationen, Layout und JavaScript-Komponenten.                                                                                                     |



# 5. Bausteinsicht - Module / Teilsysteme

### 5.1 Ebene 1 

![ClanMS - UML Systemkontext](http://87.106.169.186/images/ClanMS-Systemkontext.jpg)

### 5.3 Ebene 2 Admin-GUI
...

# 6. Laufzeitsicht

### 6.1 Installation und Seitenaufruf

**Installation**
- Der Admin installiert das System auf einem beliebigen Webserver.

**Seitenaufruf**

- Der Client sendet einen Request über das Internet an den Webserver auf dem das CMS installiert wurde. Der Webserver interpretiert den php Code und gibt die Index Seite in Form von HTML zurück. 

**Index:**
- Die Index-Seite bindet CSS und Bootstrap, eine Sidebar, einen Header, einen Footer und ein Sitemenu als Main content ein. Außerdem prüft die Index Seite, ob eine Session aktiv ist (true oder false). 
- Ist die Login-Session auf false gesetzt, hat der Benutzer die Möglichkeit, sich zu registrieren oder einzuloggen.

**Header:**
- Der Kopfbereich enthält das Logo und eine Navigation mit Verlinkungen zu verschiedenen Seiteninhalten.
Ist eine Session aktiv, werden die Sign-up und Login-Buttons mit Hilfe einer if-Bedingung durch einen Logout-Button ersetzt.

**Footer:**
- Der Fußbereich enthält Verlinkungen zu unterschiedlichen Social Media Kanälen, die im Admin-Bereich angepasst werden können.
- Eine Session hat keinen Einfluss auf diesen Bereich.

**Sitemenu:**
- Sitemenu passt den main-Bereich der Index-Seite an den entsprechenden Aufruf aus der Navigation an.
- Die Default-Einstellung integriert den Kalender und einen Willkommenstext rechts neben dem Kalender, sie entspricht dem "Home" Bereich in der Navigation

**Abbildung**

### 6.2 Registrierung

UML-Aktivitätsdiagramm des Registrier-Vorgangs
![UML - Aktivitätsdiagramm Login und Registrieren](https://github.com/dastrinken/clanms/blob/main/ressources/documentation/ClanMS-Registrierung.jpg)

Nach erfolgreicher Registrierung und Bestätigungsmail an die angegebene Email-Adresse, wird ein neuer Eintrag in der Datenbank mit den Rechten eines registrierten Benutzers angelegt. Der Benutzer kann sich im folgenden Schritt mit seiner Email-Adresse und seinem Passwort einloggen.

### 6.3 Login

UML-Aktivitätsdiagramm des Login-Vorgangs
![UML - Aktivitätsdiagramm Login und Registrieren](https://github.com/dastrinken/clanms/blob/main/ressources/documentation/ClanMS-Login%20-%20Aktivit%C3%A4tsdiagramm.jpg)

Folgendes Modell beschreibt die jeweiligen Systemzustände im Laufe des Login-Vorgangs:
![UML - Zustandsdiagramm Login-System](https://github.com/dastrinken/clanms/blob/main/ressources/documentation/ClanMS-UML%20-%20Login_Zustand.jpg)

# 7. Verteilungssicht

### 6.1  Rollen und Rechte der Clients
![image](https://github.com/dastrinken/clanms/blob/main/ressources/documentation/ClanMS-Usecase%20Homepage%20v2.jpg)
| **Bezeichnung Akteur** | **Beziehung** |                                               **Beschreibung**                                               |
|:------------------:|:----------------:|:------------------------------------------------------------------------------------------------------------:|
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


### 7.1 Admin

### 7.2 Bootstrap

### 7.3 Content

### 7.3.1 

# 8. Querschnittliche Konzepte

### 8.1   Rollen und Rechte der Clients
![image](https://github.com/dastrinken/clanms/blob/main/ressources/documentation/ClanMS-Usecase%20Homepage%20v2.jpg)
| **Bezeichnung Akteur** | **Beziehung** |                                               **Beschreibung**                                               |
|:------------------:|:----------------:|:------------------------------------------------------------------------------------------------------------:|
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


# 9. Architekturentscheidungen

# 10. Qualitätsanforderungen

# 11. Risiken

# 12. Glossar