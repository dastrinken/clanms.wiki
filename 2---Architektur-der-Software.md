# Überblick und Beschreibung
ClanMS ist ein Content-Management-System für Spielergemeinschaften jeglicher Art. 
Nachfolgendes Dokument gibt einen relevanten Einblick in die Architektur, Beweggründe und Entscheidungsprozesse im Laufe der Entwicklung.

## 1. Einführung und Ziele

### 1.1 Aufgabenstellung

**Was ist ClanMS?**
- ClanMS ist ein Content Management System zur gemeinschaftlichen Erstellung, Bearbeitung, Organisation und Darstellung digitaler Inhalte auf einer Webseite im Interesse von Spielergemeinschaften wie Clans und Gilden.
- Es bietet die Möglichkeit, unterschiedlichen Clients unterschiedliche Rollen und Verantwortungen zuzuweisen.
- Ziel des Systems ist es, der Spielergemeinschaft die Möglichkeit zu bieten, eine Internetpräsenz nach heutigen Standards aufzubauen und zu verwalten.
- Das System kann auch als kontextunabhängiges CMS genutzt werden.

**Wesentliche Features:**

- ClanMS enthält als zentrales Element einen Terminkalender, über den Events erstellt und verwaltet werden können.
- Neue Nutzer haben die Möglichkeit, sich über die Spielergemeinschaft zu informieren, sich zu registrieren und Teil des Clans/der Gilde zu werden.
- Wiederkehrende Nutzer bzw. Mitglieder können sich einloggen, ihr Profilbild ändern, sich für Events eintragen, Kommentare schreiben oder Bilder hochladen.
- Eine Benutzerverwaltung ermöglicht zusätzlich die Verwaltung von Gruppen, Gruppenzugehörigkeiten und Rollen, sowie deren Berechtigungen eigene Inhalte zu erstellen.


### 1.2 Qualitätsziele

| Qualitätsziel          |        Motivation und Erläuterung                                                                            |
|:----------------------:|------------------------------------------------------------------------------------------------------------|
| Responsive Web Design   | Die Webseite soll auf möglichst allen Endgeräten problemlos und überschaubar dargestellt werden, dafür muss das Layout und Design jederzeit flexibel sein.                                                                           |
| Einfache Bedienung/Funktionalität   | Da ClanMS von jeder beliebigen Person ohne jegliche Vorkenntnisse bedient werden können soll, ist ein selbst erklärendes GUI des Adminbereichs sowie eine einfache Aufsetzung des Systems unter Verwendung von robusten und bewährten Technologien notwendig |
| Sicherheit  | nur berechtigte Clients sollen Zugang zu bestimmten Features erhalten, zb soll nur der Admin Zugriff auf den Admin-Bereich bekommen, nur eingeloggte Clients sollen Kommentare erstellen dürfen etc.                                                                                                                 |
| Kompatibilität | Das System soll auf jedem Webserver möglichst effizient laufen |
| Nutzerinteraktion | Um Besuchern einen Anreiz zur Registrierung zu geben, erhalten eingeloggte Mitglieder mehr Funktionen als Gäste, zB Kommentare zu schreiben, ein Profilbild zu erstellen, etc.                                                                                                                        |


### 1.3 Stakeholder

| Wer?          |        Interesse, Bezug                                                                            |
|:----------------------:|------------------------------------------------------------------------------------------------------------|
| Das Projektteam | Das Team benötigt ein Projekt für das Modul SWEP und hat ein hohes Interesse daran, ein voll umfängliches, bugfreies CMS für potentielle Nutzer zu entwickeln, um das Modul zu bestehen. | 
| THM | Möchte eine eigenständig entwickelte Software von den Studenten, die in Projektteams eingeteilt wurden, um ihren Lernerfolg als Team zu beurteilen und zu benoten. |
| Potentielle Nutzer | Interessenten, die selbst eine Spielergemeinschaft gründen möchten und dafür eine Webseite mit Admin Bereich ohne Programmier-Vorkenntnissen erstellen wollen. Nutzer, die einer bereits vorhandenen Spielergemeinschaft beitreten möchten und Besucher, die sich für Spielergemeinschaften interessieren, aber nicht (oder noch nicht) beitreten möchten. |

## 2. Randbedingungen

### 2.1 Technische Randbedingungen


| Randbedingungen | Erläuterungen, Hintergrund |
|:----------------------:|------------------------------------------------------------------------------------------------------------|
| Moderate und unterschiedliche Hardware Ausstattung | Das Team besitzt unterschiedliche Geräte (PC’s und Laptops), auf denen ClanMS entwickelt wird |
| Unterschiedliche Betriebssoftware | Die Teammitglieder arbeiten mit unterschiedlicher Betriebssoftware, von Linux über Windows bis hin zu macOS |
| Implementierung in PHP und Javascript | Für die Webseite werden neben HTML und CSS hauptsächlich PHP in der Version 7.0 und, wo benötigt, Javascript eingesetzt |
| Bootstrap | Um sich viel Arbeit für das Layout und Design zu sparen, hat sich das Team für die Integrierung von Bootstrap entschieden | 

### 2.2 Organisatorische Randbedingungen

**Team:**
- Armin Prinz
- Silas Waldschmidt
- <s>Irina Imranov </s>
- Sven Kwiatkowski
- Rayan Ahmed Bhatti
- Angela Rutkowski 

**Zeitplan:**
- Ideenerstellung sowie Projektfindung für ClanMS im Dezember 2021
- Rücksprache mit Carsten Lucke, sowie Prototypen des Designs Ende Januar 2022
- Erster Sprint Anfang Februar
- Erster Prototyp für die Installation Ende Februar
- fertiger Kalender und GUI für den Adminbereich, sowie erste Ideen einer Galerie im März
- Irina Imranov hat das Entwicklungsteam im März 2022 verlassen.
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
|:----------------------:|------------------------------------------------------------------------------------------------------------|
| Architekturdokumentation | Gliederung nach dem deutschen arc-42 Template in der Version 6.0 |
| Anforderungen | Die Anforderungen werden entsprechend dem Scrum Modell als User Stories formuliert |
| Sprache (Deutsch vs Englisch) | Der Code, einschließlich Variablennamen, ID-tags und Attribute wird auf Englisch angepasst, Kommentare können sowohl auf Deutsch als auch auf Englisch formuliert sein. |


# 3. Kontextabgrenzungen

Dieser Abschnitt befasst sich mit dem Umfeld des Systems, aufgeführt wird dabei sowohl der fachliche (Benutzer / Akteure) als auch der technische Kontext (Systeme / Schnittstellen).


### 3.1 Fachlicher Kontext

![Kontextabgrenzung - Fachlicher Kontext](https://github.com/dastrinken/clanms/blob/main/ressources/documentation/ClanMS-Systemkontext.jpg)
|:------:|
| *Fachlicher Kontext* |

**Admin**
- Das System wird von einem Admin aufgesetzt, welcher anschließend über alle Rechte verfügt und Zugriff auf das Admin-GUI hat, mit dem er die Rechte aller anderen Registrierten Nutzer, sowie den Inhalt der Seite verwalten kann.

**Gast**
- Jeder erstmalige Besucher der Seite ist ein Gast. Dieser kann lediglich den Inhalt der Seite ansehen oder sich Registrieren um einen Account anzulegen.

**Benutzer mit Account**

 Es gibt verschiedene Arten von Nutzern auf der Seite, der Admin weist jedem Nutzer spezifische Rechte zu.
  
 - Der Registrierte: Ein Gast der sich einen Account angelegt hat und keiner Nutzergruppe zugeteilt wurde. Diese Nutzer verfügen über eine eigene 
                    Profilseite so wie die Möglichkeit, Kommentare zu verfassen.

 - Das Mitglied:     Ein Account dem die Nutzergruppe des Mitgliedes in der Gemeinschaft zugewiesen wurde. Es ist dieser Gruppe möglich, mit allen 
                    Systemen der Seite, beispielsweise dem Eventsystem zu interagieren. 

 - Der Moderator:    Eine vom Admin zugewiesene Rolle für Mitglieder, ihr ist es möglich, in Verwaltender Rolle mit allen Inhaltssystemen der Seite zu 
                    interagieren.


### 3.2 Technischer Kontext

![Kontextabgrenzung - Technischer Kontext](https://github.com/dastrinken/clanms/blob/main/ressources/documentation/ClanMS-Technischer%20Kontext.jpg)
|:--------:|
| *Technischer Kontext* |  
 
**Apache Webserver (Fremdsystem)**
* Das System wird auf einem Apache Webserver, welcher nicht Teil von ClanMS ist, betrieben. Dieser Webserver dient dazu, die Interaktion zwischen Browser 
  und System zu ermöglichen.

**Webbrowser (Fremdsystem)**
* Hierbei handelt es sich um die Benutzeroberfläche des menschlichen Users. Es kann jeder herkömmliche Webbrowser verwendet werden.

# 4. Lösungsstrategie

### 4.1 verwendete technologien

ClanMS ist ein CMS, eine Software für Clans und Gilden, um Content auf Webseiten zu verwalten.

Für die Erstellung der Webseite wird ein Linux Webserver mit einer Datenbank in PHP benötigt.
Die Datenbank ist die Voraussetzung für den Webseitenbetreiber, um Inhalte darin zu speichern und zu verwalten.
Der Webseitenbetreiber setzt ClanMS inklusive Datenbank auf einem Apache Webserver auf und kann Inhalte durch die Admin-GUI ohne jegliche Programmierkenntnisse verwalten. Sämtliche Inhalte, die sich durch den Admin verwalten lassen, werden in MariaDB, einem Open Source DBMS gespeichert. 
Mit Hilfe von Bootstrap wird die Struktur und Darstellung der Inhalte definiert.
  


| Bezeichnung Akteur / System |                                                                             Beschreibung                                                                            |
|:---------------------------:|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Besucher                    | Besucher fordert Homepage an und bekommt diese vom System geliefert.                                                                                                |
| Admin                       | Administratoren haben die Möglichkeit Änderungen am laufenden System vorzunehmen. Beispiel: Änderungen am Design, Module hinzufügen/entfernen, Datenbank verwalten. |
| Admin-GUI                   | Schnittstelle zwischen Administrator und System                                                                                                                     |
| Homepage                    | System bestehend aus einzelnen Teilmodulen.                                                                                                                         |
| Datenbank                   | Datenbanksystem zur Verwaltung von Nutzer- und Systemdaten.                                                                                                         |
| Bootstrap                   | Liefert Designinformationen, Layout und JavaScript-Komponenten.   

Folgend eine kurze Beschreibung der verwendeten Technologien, diese werden in [Kapitel 9 Architekurentscheidungen](https://github.com/dastrinken/clanms/wiki/2---Architektur-der-Software#9-architekturentscheidungen) weiter ausgeführt.

| Verwendete Technologie |        Beschreibung                                                                            |
|:----------------------:|------------------------------------------------------------------------------------------------------------|
| PHP   |   PHP ist eine Skriptsprache für das serverseitige Generieren von Webinhalte und eine gängige Methode für CM-Systeme. PHP bietet eine breite Datenbankunterstützung |
| JavaScript | Front-End Skriptsprache. Vor allem zum generieren von Client-seitigen Inhalten wie dem Kalender verwendet.  | 
| HTML/CSS  | Während HTML für Seiteninhalte der ClanMS Webseite zuständig ist, ist CSS für die Formatierung der Seiteninhalte zuständig  |                                                                                                       
| Bootstrap | Bootstrap ist ein Frontend-CSS-Framework. Bootstrap basiert auf HTML, CSS und Javascript und bietet verschiedene HTML-Komponenten, die individuell angepasst werden können |
| jQuery | Ist ein JavaScript Framework. Wird im Kontext des Projekts vor allem als Schnittstelle zwischen Front- und Back-End verwendet (AJAX) |
| Apache HTTP Server | Auf einem Apache Server wird ClanMS aufgesetzt |
| MariaDB | Ist ein Open Source Datenbankmanagement System und lässt sich leicht in sämtlichen Systemen integrieren |
| SimpleMDE | Ein, in JavaScript geschriebener, Open-Source Markdown Editor, ermöglicht Beiträge auf der Seite als Markdown zu formatieren. |
| Parsedown | Ein PHP Open-Source Markdown Parser, ermöglicht die Ausgabe von Markdown formatiertem Text. |                                                                                                  |



# 5. Bausteinsicht - Module / Teilsysteme
Folgende Abbildung bietet einen Gesamtüberblick über den Aufbau des Systems. Auf die einzelnen Verfeinerungsebenen wird im Folgenden noch detaillierter eingegangen.
![Bausteinsicht Übersicht](https://github.com/dastrinken/clanms/blob/main/ressources/documentation/ClanMS-Bausteinsicht.jpg)
|:----:|
|*Bausteinsicht Übersicht*|

## 5.1 Bausteinsicht Verfeinerungsebene 1

ClanMS zerfällt im wesentlichen in 3 Subsysteme, die gestrichelten Pfeile stellen Abhängigkeiten der Subsysteme untereinander dar.  

![Bausteinsicht Ebene 1](https://github.com/dastrinken/clanms/blob/main/ressources/documentation/ClanMS-Bausteinsicht%20Ebene%201.jpg)
|:-----:|
|*Bausteinsicht Ebene 1*|  


| Subsystem | Beschreibung |
|:---------:|-----------------------------------------|
| System | Stellt die Datenbankverbindung her und ermöglicht das Registrieren und Anmelden von Nutzern |
| Content | Dient der Darstellung allem, dem Nutzer sichtbaren Seiteninhalts.   |
| Admin | Dient der Verwaltung aller Seiteninhalte | 

### 5.1.1 Blackbox-Beschreibung Core
| Bezeichnung | Bedeutung |
|:-----------:|-----------|
| Name | System | 
| Zweck & Verantwortlichkeit | Bereitet alle Zugriffe auf die Datenbank vor. Verantwortet die Abwicklung der Anmeldung, Registrierung und Profilbearbeitung. |
| Schnittstellen | Ausgehend: Liefert anderen Komponenten Datenbankverbindung mittels Funktion connect_DB(). |
| Code-Artefakte | Code liegt in `/System` und Unterordnern |
| Erfüllte Anforderungen | Umfasst unter anderem User Stories 1.6, 2.3 und 2.6 |



### 5.1.2 Blackbox-Beschreibung Content
| Bezeichnung | Bedeutung |
|:-----------:|-----------|
| Name | Content | 
| Zweck & Verantwortlichkeit | Verantwortet das Auslesen und die Darstellung der dem Nutzer sichtbaren Module und derer Inhalte |
| Schnittstellen | Eingehend: Von System, zwecks Datenbankverbindung. Datenbank, zwecks anzuzeigender Inhalte. Ausgehend: Zu Admin, zwecks Nutzerinformationen |
| Code-Artefakte | Code liegt in `/Content` und Unterordnern |
| Erfüllte Anforderungen| Anzeige diverser Seiteninhalte |
| Variabilität | Kann modular erweitert werden. [Siehe 8.2.2](https://github.com/dastrinken/clanms/wiki/2---Architektur-der-Software#822-gui-integration) |


### 5.1.3 Blackbox-Beschreibung Admin
| Bezeichnung | Bedeutung |
|:-----------:|-----------|
| Name | Admin | 
| Zweck & Verantwortlichkeit | Verantwortet das Verwalten der Seiteninhalten  |
| Schnittstellen | Eingehend: Von System, zwecks Datenbankverbindung. Datenbank, zwecks Lesen von Datenbankeinträgen. Ausgehend: Datenbank, zwecks schreiben von Datenbankeinträgen |
| Code-Artefakte | Code liegt in `/Admin` und Unterordnern |
| Erfüllte Anforderungen | Verwaltung aller Seiteninhalte |
| Variabilität | Kann modular erweitert werden. [Siehe 8.2.2](https://github.com/dastrinken/clanms/wiki/2---Architektur-der-Software#822-gui-integration) |

## 5.2 Bausteinsicht, Verfeinerungsebene 2
### 5.2.1 Beschreibung Core
Core beschreibt den Kern des Systems, also die Dateien, welche die Basis des Systems bilden und alle anderen, die dem Nutzer zugerichtete Inhalte einbinden.  
 
Dateien, die zu dem Core gehören sind:
* Der Systemordner
* Index.php
* site.php
* footer.php

### 5.2.2 Whitebox-Sicht Content
| Bezeichnung | Bedeutung |
|:-----------:|-----------|
| Whitebox zu  | Content |
| Übersichtsdiagramm| Siehe unten |
| Lokale Beziehungen und Abhängigkeiten | Abhängig von Core, zwecks Datenbankzugriff und Einbindung von Inhalten |
| Entwurfsentscheidungen | Alle beinhalteten Module wurden bewusst einheitlich nach dem gleichen Schema gebaut [siehe 5.2.2.1](https://github.com/dastrinken/clanms/wiki/2---Architektur-der-Software#5221-blackbox-beschreibung) |

![Bausteinsicht Content](https://github.com/dastrinken/clanms/blob/main/ressources/documentation/Bausteinsicht-Content%20Detail)
|:-------:|
| *Bausteinsicht Content* |

#### 5.2.2.1 Blackbox-Beschreibung
Um modulare Erweiterung zu erleichtern, sind die Blackboxen in Content nach dem gleichen Schema gebaut und ähneln sich in ihrer Funktionalität. Daher wird hier nur eine der Komponenten exemplarisch beschrieben, hier der Newsblog
 
| Bezeichnung | Bedeutung |
|:-----------:|-----------|
| Name | Newsblog | 
| Zweck & Verantwortlichkeit | Verantwortet das Darstellen der Newsbeiträge |
| Schnittstellen | Eingehend: Von System, zwecks Datenbankverbindung. Datenbank, zwecks Lesen von Datenbankeinträgen.  |
| Code-Artefakte | Code liegt in `/Content/Newsblog` und Unterordnern |
| Erfüllte Anforderungen | Anzeige von Blogeinträgen und Kommentarfunktion |

![Whitebox component content](https://github.com/dastrinken/clanms/blob/main/ressources/documentation/ClanMS-Bausteinsicht%20content-component.jpg)
|:-----:|
| *Whitebox Component Content* |

### 5.2.3 Whitebox-Sicht Admin
| Bezeichnung | Bedeutung |
|:-----------:|-----------|
| Whitebox zu | Admin |
| Übersichtsdiagramm| Siehe unten |
| Lokale Beziehungen und Abhängigkeiten | Abhängigkeit von Core, zwecks Datenbankzugriff|
| Entwurfsentscheidungen | Anders als bei Modulen von Content können Module unabhängig von Core dargestellt werden. Die Module wurden ebenfalls bewusst einheitlich nach dem gleichen Schema gebaut [siehe 5.2.3.1](https://github.com/dastrinken/clanms/wiki/2---Architektur-der-Software#5231-blackbox-beschreibung) |

![Bausteinsicht Admin](https://github.com/dastrinken/clanms/blob/main/ressources/documentation/ClanMS-Bausteinsicht%20admin.jpg)
|:---:|
| *Bausteinsicht Admin* |

#### 5.2.3.1 Blackbox-Beschreibung
Analog zu Content wurden auch die in Admin liegenden Blackboxen nach dem gleichen Schema gebaut und ähneln sich in ihrer Funktionalität. Daher wird auch hier nur eine Komponente exemplarisch beschrieben, hier die Verwaltung des Newsblogs.

| Bezeichnung | Bedeutung |
|:-----------:|-----------|
| Name | Newsblog | 
| Zweck & Verantwortlichkeit | Verantwortet die Darstellung aller Blogeinträge als Übersicht und das Verwalten (Erstellen, Bearbeiten, Löschen) von Blogeinträgen |
| Schnittstellen | Eingehend: Von System, zwecks Datenbankverbindung. Datenbank, zwecks Lesen von Datenbankeinträgen. Ausgehend: Datenbank, zwecks Schreiben von Datenbankeinträgen |
| Code-Artefakte | Code liegt in `/Admin/Newsblog` und Unterordnern |
| Erfüllte Anforderungen | Anzeige von Übersich von Blogeinträgen, Verwalten von Blogeinträgen und Anzeige/Verwaltung von Kommentaren |

![Bausteinsicht Whitebox- component admin](https://github.com/dastrinken/clanms/blob/main/ressources/documentation/ClanMS-Bausteinsicht%20admin-component.jpg)
|:----:|
| *Bausteinsicht Component Admin* |

# 6. Laufzeitsicht
Folgendes Sequenzdiagramm zeigt Beispielhaft den Ablauf eines Requests, der vom Benutzer an den Webserver über den
Front Controller gestellt wird. Im Beispiel sieht man den Request eines Benutzers, der sich den Newsblog anzeigen lassen möchte, dieses Beispiel kann man jedoch ebenso auf den größten Teil der Requests beziehen, die vom Besucher über ClanMS übermittelt werden.

![Laufzeitdiagramm - Newsblog](https://github.com/dastrinken/clanms/blob/main/ressources/documentation/ClanMS-Laufzeitsicht%20-%20Newsblog.jpg)
|:----:|
| *Laufzeitdiagramm - Newsblog* |

### 6.1 Requestvorgang
Wenn ein Benutzer auf einen Menüpunkt klickt (im Beispiel: Newsblock), löst der auf dem Endgerät laufende Browser einen HTTP GET Request mit dem Namen und Wertpaar "nav" und "news" aus und sendet diesen an den Webserver Apache.

### 6.2 Webserver übergibt Request an PHP
Apache übergibt den Request an PHP. PHP interpretiert diesen und führt entsprechend Programmcode aus. Nach erfolgreicher oder auch nicht erfolgreicher Ausführung sendet der Webserver seinen Response.
ClanMS besitzt eine Index-Seite als Einstiegspunkt, die als Front Controller dient.

### 6.3 Front Controller
Der Benutzer befindet sich stets auf der Seite index.php, diese bindet sämtliche funktional notwendigen Komponenten, sowie den angeforderten Inhalt mit ein. Zu den funktionalen Komponenten zählen der Header mit integrierter Navigation und Kontrollstruktur, ein Footer mit einstellbaren Social-Media Buttons sowie alle benötigten Skripte.

### 6.4 Datenbankzugriff
Durch den übergebenen GET Parameter "news" bindet PHP die Seite newsblog_functions.php in den Mainbereich der Index.php ein. Die newsblog_functions.php wiederum bindet db_functions.php ein, welche die Funktion connect_DB() aufruft. Diese stellte eine Verbindung mit der Datenbank her und liefert ein MySQLi Objekt zurück. Die Funktion showAllNews() kann dieses Objekt verwenden um eine Datenbankabfrage durchzuführen und die gelieferten Daten für die weitere Darstellung zu verarbeiten.

### 6.5 HTTP Response an den Client
Apache nimmt die Daten entgegen und sendet einen HTTP-Response an den Browser. Der Browser rendert das Ergebnis und gibt dieses dem Benutzer in Form einer Kombination aus HTML für Inhalte, CSS für Formatierung und JavaScript für interaktive Elemente aus.
Im Browser erscheinen nun alle Newsblogeinträge aus der Datenbank in aufgelisteter Form, diese werden durch die eingebundenen Bootstrap und style.css Dateien grafisch dargestellt. JavaScript ermöglicht dem Benutzer weitere Informationen zu dem Blogeintrag auszuklappen, z.B. alle vorhandenen Kommentare auszuklappen und einzusehen.

### 6.6 HTTP Statuscodes
Zusammen mit der Response sendet der Apache Server immer einen Rückgabewert. Der HTTP Statuscode 200 zeigt dem Client, dass alles in Ordnung ist und die Response problemlos verschickt wurde. Typ 403 bedeutet Forbidden und wird gesendet, wenn der Client keine Zugangsberechtigung auf die angefragten Inhalte hat. Typ 404 not found wird gesendet, wenn die Seite oder Ressource nicht gefunden werden konnte.
Insgesamt gibt es viele verschiedene Statuscodes, die den Client über den Erfolg oder Misserfolg einer Response informieren.



# 7. Verteilungssicht


Diese Sicht beschreibt den Betrieb von ClanMS. Als großteils in PHP entwickelte Webanwendung, verteilt sich die Anwendung auf den clientseitigen Webbrowser und den serverseitigen Webserver mit Datenbank.

Client-Randbedingungen:
* Webbrowser
* Internetanbindung

Webserver-Randbedingungen:
* PHP 7.x oder neuer
* Datenbank: MariaDB, MySQL oder kompatibles System
* ClanMS Ordnerstruktur auf Server deployed
* eingerichtete Datenbank

## 7.1 Verteilung System


### 7.1.1 Übersicht Verteilungsumgebung
![Verteilungsdiagramm ClanMS](https://github.com/dastrinken/clanms/blob/main/ressources/documentation/ClanMS-Verteilungsdiagramm.jpg)
|:----:|
|*UML Deployment Diagram*|

In Apache2 liegt der Quellcode sämtlicher Module. In MariaDB ist die Datenbank des Systems, inklusive aller Einträge, hinterlegt.
Ein Webbrowser bildet die Schnittstelle zwischen Nutzer, dem Webserver Apache2 und der Datenbank MariaDB.

### 7.1.2 Verteilungsartefakte
Die folgende Tabelle ordnet die Bausteine des Systems der oben dargestellten Verteilungsumgebung zu, dies wird in der darauffolgenden Grafik visualisiert.

| Verteilungsartefakt | Baustein (aus Bausteinsicht)|
|:------------------:|----------|
| Apache2 | Core |
| | gallery (content) |
| | about_us (content) |
| | newsblog (content) |
| | calender (content) |
| | faq (content) |
| | Impressum (content) |
| | gallery (admin) |
| | newsblog (admin) |
| | groups (admin) |
| | dashboard (admin) |
| | events (admin) |
| | user (admin) |
| MariaDB | Core |
| | gallery (content) |
| | newsblog (content) |
| | calender (content) |
| | faq (content) |
| | gallery (admin) |
| | newsblog (admin) |
| | groups (admin) |
| | dashboard (admin) |
| | events (admin) |
| | user (admin) |

![Verteilungssicht Artefakte](https://github.com/dastrinken/clanms/blob/main/ressources/documentation/ClanMS-Veteilungsartefakte.jpg)
|:----:|
|*Übersicht Artefakte*|

# 8. Querschnittliche Konzepte

Der folgende Abschnitt beschreibt allgemeine Strukturen und Aspekte, die systemweit gelten. Darüber hinaus bietet er Informationen, wie mit Teilsystemen und -aspekten umzugehen ist.

## 8.1 Datenbank

### 8.1.1 Anforderungen an die Datenbank

> Um dem Nutzer zu ermöglichen, Inhalte zu verwalten und zu betrachten sollen diese dynamisch zur Laufzeit eingefügt und aktualisiert werden können.

Grundlage hierfür bietet ein Datenbanksystem. Der wichtigste Aspekt der Datenbasis soll sein, selbst bei großen und komplexen Datenmengen eine entsprechende Konsistenz zu gewährleisten. Dies erfordert ein entsprechendes Datenmodell unter Beachtung der Umgangsvorschriften des Datenmanagements.

### 8.1.2 Architektur der Datenbank

Die oben beschriebenen Anforderungen wurden in folgendem ER-Modell umgesetzt:

![Datenbank - ERM](https://github.com/dastrinken/clanms/blob/main/ressources/documentation/ClanMS-Datenbank%20%C3%84nderung.jpg)
|:-----:|
| *Datenbank ER-Modell* |

*Ergänzung zum Modell:*
Auf Grund multipler Fremdschlüsselvererbungen innerhalb einzelner Relationen kann das Datenmanagement durchaus komplex werden und bei falscher Benutzung zum entstehen von Datenmüll führen. Um die Datenbasis dahingehend durch automatisches Löschen dieser Daten konsistent zu halten wurden bei der Erstellung zwei Trigger hinzugefügt. Diese werden hier noch einmal gesondert, da nicht dem Modell zu entnehmen, aufgeführt:

1.  "delete_enrolls"

```SQL
--
-- Trigger `clanms_event`
--
DROP TRIGGER IF EXISTS `delete_enrolls`;
DELIMITER $$
CREATE TRIGGER `delete_enrolls` BEFORE DELETE ON `clanms_event` FOR EACH ROW BEGIN
    DELETE FROM clanms_event_enrolls WHERE clanms_event_enrolls.id_event = OLD.id;
END
$$
DELIMITER ;
```

Sorgt dafür, dass beim Löschen eines Events jegliche davon abhängigen Eventanmeldungen mit gelöscht werden.

2.  "delete_images"

```SQL
--
-- Trigger `clanms_gallery_images`
--
DROP TRIGGER IF EXISTS `delete_images`;
DELIMITER $$
CREATE TRIGGER `delete_images` AFTER DELETE ON `clanms_gallery_images` FOR EACH ROW BEGIN
    DELETE FROM clanms_images WHERE id = OLD.id_image;
END
$$
DELIMITER ;
```

Sorgt dafür, dass beim Löschen einer Gallerie auch die entsprechend zugeordneten Bilder mit gelöscht werden.

### 8.1.2 Aufsetzen und Befüllen der Datenbank

Die Datenbank wird bei Installation des Systems automatisch befüllt. Zu diesem Zweck und falls es notwendig sein sollte, die Datenbank manuell zu befüllen, wird die Abbilddatei `clanms.sql` im Verzeichnis `/system/` mitgeliefert.

### 8.1.3 Integration und Zugriff auf die Datenbank

Die Datenbankintegration erfolgt im "Kern" des Systems ([unter 5.2.1](https://github.com/dastrinken/clanms/wiki/2---Architektur-der-Software#521-beschreibung-core) - Bausteinsicht und hier folgend als core beschrieben). Teil des core ist die Datei `db_functions.php`, welche bei Aufruf der Funktion `connect_DB();` die Datenbankverbindung herstellt und ein mysqli-Objekt zurück liefert:

```PHP
/** Establish a database-connection and return the mysqli-object
     * @return Object The mysqli-object
     */
    function connect_DB() {
        global $installFlag, $dbhost, $dbuser, $dbpw, $db;
        $mysqli = new mysqli($dbhost, $dbuser, $dbpw, $db);
        if($mysqli->connect_error) {
            if($installFlag == false) {
                die("Connection to Database failed..." . $mysqli->connect_error);
            } else {
                header('Location: ./install');
            }
        } else {
            return $mysqli;
        }
    }
```

Die Zugangsdaten zur Datenbank sind in der Datei `db_settings.php` zu finden und werden im Laufe der Installation des Systems oder händisch eingetragen.

Die jeweilige weitere Verwendung des Objekts obliegt dem jeweiligen Script. Zu beachten sind also jeweilige Sicherheitsmaßnahmen, vor allen Dingen beim Umgang mit direkten Benutzereingaben. Außerdem sollte darauf geachtet werden, die Verbindung, sobald nicht mehr benötigt, zu schließen. Eine dahingehend Beispielhafte Verwendung zeigt die Funktion selectOneRow_DB(), ebenfalls in der Datei `db_functions.php` zu finden:

```PHP
function selectOneRow_DB($column, $tablename, $condition, $value) {
        $mysqli = connect_DB();

        $column = mysqli_escape_string($mysqli, $column);
        $tablename = mysqli_escape_string($mysqli, $tablename);
        $condition = mysqli_escape_string($mysqli, $condition);
        $value = mysqli_escape_string($mysqli, $value);
        
        $query = "SELECT $column FROM $tablename WHERE $condition=$value";
        $select = $mysqli->query($query);
        while($row = $select->fetch_row()) {
            $return = $row[0];
        }
        $select->close();
        $mysqli->close();
        return $return;
    }
```

Für INSERT- oder UPDATE-Statements, die von direkten Benutzereingaben aufgerufen werden sollen, empfehlen wir mit prepared-Statements zu arbeiten um möglichst gut einer böswilligen Nutzung des Systems entgegenzuwirken. Beispielhaft an der Funktion saveSocialMedia() zu sehen:

```PHP
function saveSocialMedia($id, $checked, $content) {
    if($content != "") {
        $checked = $checked == "true" ? 1 : 0;
        $mysqli = connect_DB();
        $update = $mysqli->prepare("UPDATE clanms_social_media SET url=?, display=? WHERE id=?");
        $update->bind_param("sii", $content, $checked, $id);
        $update->execute();
        $update->close();
        $mysqli->close();
    }
}
```

(zu finden in `/admin/dashboard/settings_functions.php` ).

## 8.2 GUI

ClanMS bietet dem Anwender zwei grundlegend verschiedene Weboberflächen, mit unterschiedlichen Anforderungen und entsprechender Umsetzung. Die im folgenden Nutzersicht genannte Oberfläche ist das Frontend und dient der optisch ansprechenden Aufbereitung der gespeicherten Daten. Bei der Entwicklung standen hier also vor allem anderen gestalterische Aspekte und die User Experience im Vordergrund. Die dem gegenübergestellte Administratorsicht dient dazu, als Backend Inhalte der Seite (also die Datengrundlage) ohne Programmierkenntnisse verwalten zu können. Hier war bei der Entwicklung vor allem die Funktionalität und Bedienbarkeit entscheidend, ohne jedoch zu große Abstriche hinsichtlich Gestaltung hinnehmen zu müssen.

### 8.2.1 GUI-Konzept
#### Nutzersicht
Das Layout der Nutzersicht kann grob in drei Bereiche aufgeteilt werden: Header, Content und Footer. Der Header enthält ein Logo sowie die komplette Seitennavigation und gibt der Seite ihr typisches Aussehen. Der Contentbereich wird von den jeweiligen Modulen befüllt und der Footer enthält einen Hinweis auf ClanMS, das Impressum, sowie Social-Media links, die vom Benutzer nach Bedarf angepasst werden können. Im folgenden wird nur auf einige Besonderheiten hingewiesen und ein grober Überblick ermöglicht, nicht jedes einzelne Layout-Element beschrieben.

Das Layout der Nutzersicht wurde auf Grund der ermittelten Anforderung nach einem Responsive Design nach dem Prinzip "Mobile First" entworfen und mit Bootstrap umgesetzt.
Wie beschrieben ist die gesamte Navigation in den am oberen Rand platzierten Header integriert und bewegt sich vertikal mit dem Bildlauf. Da dies auf kleineren Bildschirmen zu viel Platz einnimmt, und so die Sicht auf den eigentlichen Inhalt einschränkt, wird dessen Verhalten mit JavaScript angepasst. Je nach Bildschirmgröße wird ihm die Bootstrap-Klasse "sticky-top" hinzugefügt. Das geschieht über folgende Funktion (`system/js/script.js`):
```JS
// Device width, making header sticky
function makeItSticky(dwidth) {
    var header = document.getElementById("stickyHeader");
    if (dwidth.matches) {
        header.classList.add("sticky-top");
    } else {
        if(header.classList.contains("sticky-top")) {
            header.classList.remove("sticky-top");
        }
    }
}
var dwidth = window.matchMedia("screen and (min-width:768px)");
makeItSticky(dwidth);
dwidth.addEventListener("change", makeItSticky);
```
Inhalte werden dynamisch je nach angewähltem Menüpunkt ausgegeben. Dafür sorgt ein entsprechendes PHP-Script, auf welches unter 8.2.2 noch etwas genauer eingegangen wird. Die Hauptsächliche Darstellung der Seite erfolgt durch den main-Bereich in `index.php`:

```HTML
<main>
	<div class="container">
		<div class="row">
			<div class="col">
				<!-- interface for all user contents: site.php -->
				<?php require(__DIR__."/site.php") ?>

			</div>
		</div>
		<div class="row"><!-- Footer -->
			<?php include("./footer.php"); ?>
		</div>
	</div>
</main>
```

#### Administratorsicht
Im Gegensatz zur Nutzersicht wurde davon ausgegangen, dass Inhalte an einem Gerät mit entsprechender Bildschirmgröße verwaltet werden. Die Administratorsicht teilt sich also in header - sidebar - content auf. Die Navigation erfolgt über ein- und ausklappbare Teilmenüs (Accordions) innerhalb der Sidebar (siehe `/admin/sidebar.php`). Die entsprechende Darstellung der zu verwaltenden Inhalte wird asynchron über JavaScript geladen.

### 8.2.2 GUI-Integration

Jedes einzelne Teilstück des Systems soll sowohl eine Nutzersicht (Frontend), als auch eine Administratorsicht zur Verwaltung der Inhalte (Backend) bieten. Folgendes Aktivitätsdiagramm zeigt die zu Grunde liegenden Überlegungen Beispielhaft am Modul "Kalender":
![UML - Kalender](https://github.com/dastrinken/clanms/blob/main/ressources/documentation/ClanMS-Kalender.jpg)
|:---:|
|*Aktivitätsdiagramm Kalender*|

Bei dem Vorhaben eine neue Unterseite in ClanMS zu integrieren, soll der folgende Abschnitt eine Hilfestellung bieten, indem die grobe Struktur zusammengefasst und die allgemeine Vorgehensweise erklärt wird. Die grundlegenden Schritte sind:

1.  Nutzersicht im Frontend einbinden
2.  Administratorsicht im Backend hinzufügen

#### 1 - Nutzersicht einbinden
Der darzustellende Inhalt sollte sich in einem eigenen Ordner mit ähnlicher Namenskonvention innerhalb des Verzeichnisses /content/ befinden. Die Scriptdatei, die den Inhalt der einzufügenden Seite darstellt muss anschließend noch integriert werden.
Dazu dient die Datei `site.php` als Schnittstelle. Hier befinden sich sowohl die Navigation der Homepage, als auch der Teil, der das entsprechende PHP-Script einbindet und/oder direkt Funktionen aufrufen kann.

Für einen neuen Menüpunkt muss also die Hauptnavigation in oben genannter Datei angepasst, und einfach um einen Listeneintrag erweitert werden (oder als Hyperlink auf index.php an beliebiger Stelle der Homepage):

```HTML
<!-- Hauptnavigation (oben) -->
<ul class="nav justify-content-center">
    <li><a href="./" class="nav-link px-2 link-dark nav-darkmode">Home</a></li>
    <li><a href="./?nav=news&page=1" class="nav-link px-2 link-dark nav-darkmode">Blog</a></li>
    <li><a href="./?nav=info" class="nav-link px-2 link-dark nav-darkmode">About us</a></li>
    <li><a href="./?nav=calendar" class="nav-link px-2 link-dark nav-darkmode">Events</a></li>
    <li><a href="./?nav=gallery" class="nav-link px-2 link-dark nav-darkmode">Gallery</a></li>
    <li><a href="./?nav=faq" class="nav-link px-2 link-dark nav-darkmode">FAQ</a></li>
    <!-- <li><a href="./?nav=42" class="nav-link px-2 link-dark nav-darkmode">!!Template for new module!!</a></li> -->
</ul>
```

Wie im gezeigten Listing zu sehen, enthält der href-Teil des a-Tags den GET-Parameter "nav" mit einem jeweiligen Wert. Im zweiten Schritt muss nur noch in der entsprechenden Kontrollstruktur weiter unterhalb eine neue Verzweigung ergänzt werden:

```PHP
if($_GET['code']) {
            include(__DIR__."/system/account/login/activation.php");
        } elseif($_GET['nav'] === 'news') {
            include(__DIR__."/content/newsblog/newsblog_functions.php");
            showAllNews();
        } elseif($_GET['nav'] === 'info') {
            include(__DIR__."/content/about_us/about_us.php");
        } elseif($_GET['nav'] === 'profile') {
            include(__DIR__."/system/account/settings.php");
        } elseif($_GET['nav'] === 'calendar') {
            include(__DIR__."/content/calendar/calendar_functions.php");
            include(__DIR__."/content/calendar/calendar_page.php");
        } elseif($_GET['nav'] === 'gallery') {
            include(__DIR__."/content/gallery/gallery_functions.php");
            getGalleriesFromDB();
        } elseif($_GET['nav'] === 'faq'){
            include(__DIR__."/content/faq/faq_functions.php");
            include(__DIR__."/content/faq/faq.php");
        } elseif($_GET['nav'] === 'imp') {
            include(__DIR__."/content/impressum/impressum_funtions.php");
            include(__DIR__."/content/impressum/impressum.php");
        } /* elseif($_GET['nav'] === '42') {
            -- Template for new modules --
        } */
        else { include(__DIR__."/content/calendar/calendar_functions.php");
            include(__DIR__."/content/calendar/eventorganizer/widget.php");
        }
```

#### 2 - Administratorsicht hinzufügen
Analog zum ersten Schritt der Nutzersicht muss auch hier ein eigenes Verzeichnis in `/admin/` angelegt werden, darin enthalten eine Datei, die den Ajax-Request der admin.js entgegennimmt und den gewünschten Inhalt und Funktionalität zurückgibt. Anschließend muss diese Datei in die entsprechende Kontrollstruktur eingefügt werden. Dafür eignet sich Beispielsweise ein neues Listenelement oder eigenes Menü/Accordion in der sidebar.php, prinzipiell gibt es hier jedoch keine Einschränkungen.

```HTML
<a id="newsLink" class="nav-link" href="#" onclick="getTableView('newsblog', 'content', 'all'); setActive(this.id); return false;">
                                    Newsblog
                                </a>
```
In diesem Beispiel wird die Funktion `getTableView(Ordner, Dateiname, Anzeigeoption);` über die Sidebar aufgerufen, die einen Ajax-Request auf die entsprechende Datei ausführt. Die Funktion befindet sich in der Datei admin.js, die um die jeweils benötigte Funktionen ergänzt (oder bestehende erweitert) werden kann. Beispielsweise könnte mit:
 ```JS
var mainContent = document.getElementById("mainContentWrapper");
```
der Anzeigebereich selektiert und dessen Inhalt nach Ausführung des Requests durch den gewünschten ersetzt werden.
Um die Rechteverwaltung zu ermöglichen und zugriff auf Systemfunktionen wie beispielsweise connect_DB() zu haben, kann die zugehörige Script-Datei in adminfunctions.js über include_once eingebunden werden. Diese kann ebenfalls dazu genutzt werden, POST- oder GET-Parameter entgegenzunehmen und bspw. synchrone PHP-Funktionen auszuführen.

## 8.3   Rechte und Rollenkonzept
Um kontrollieren zu können, welcher Nutzer welchen Inhalt verwalten darf, wurde folgendes Rechte- und Rollenkonzept entwickelt. Die zu Grunde liegenden Überlegungen sind in nachfolgender Usecase-Modellierung ersichtlich. Die Nutzer sind in Gruppen eingeteilt, welche unterschiedliche Rechte besitzen. *Hinweis: Mit diesen Rollen wird ClanMS ausgeliefert. Diese können zur Laufzeit nach Wunsch des Nutzers angepasst werden, auch neue Gruppen mit anderen Rechten sind möglich*

### 8.3.1 Konzeptionelle Überlegungen
![image](https://github.com/dastrinken/clanms/blob/main/ressources/documentation/ClanMS-Usecase%20Homepage%20v2.jpg)
|:----:|
|*Use-Case Rechte und Rollen*|  
 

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

### 8.3.2 Werte / Stufen
Das Rechtesystem besteht aus drei festgelegten Werten, die jeweils die "Berechtigungsstufe" angeben:
```PHP
    /* Rights values */
    define('VAL_MIN', 25);
    define('VAL_MOD', 50);
    define('VAL_ADM', 75);
```
*Zu finden in `/system/constants.php`*
Das Rechtesystem in seiner aktuellen Form ist nicht auf Veränderungen vorbereitet, jegliche Integration neuer Stufen bedingt eine Änderung der entsprechenden Tabelle innerhalb der Datenbank, dort sind momentan nur 25-er Schritte von 0-100 möglich.

**Erläuterung der Werte:**
- `VAL_MIN` repräsentiert die niedrigste Stufe. Der darunterliegende Wert (0) bedeutet, eine Benutzergruppe besitzt kein Recht auf ein Teilsystem / eine Funktion zuzugreifen.
- `VAL_MOD` ist der Wert für einen Moderator. Dieser soll über eigene Inhalte verfügen und diese Verwalten dürfen. Er darf keine Inhalte von anderen Moderatoren oder Administratoren verwalten.
- `VAL_ADM` ist der höchste vergebene Wert und ermöglicht voll umfängliche Kontrolle über alle Nutzerinhalte.

Soll nun ein Inhalt geschützt werden, ist eine entsprechende Schranke einzubauen, mehr dazu unter 8.3.3 - Integration.

### 8.3.3 Integration
Das Rechtesystem ist bereits auf der gesamten Seite eingebunden. Sollte ein neuer Bereich entstehen, der keine Verbindung zu index.php oder adminfunctions.php besitzt, so muss einmalig die Datei rights_system.php eingebunden werden:
```PHP
require_once(__DIR__."/rights_system.php");
```
*Die Datei befindet sich unter `/admin/scripts/`*

Damit werden alle benötigten Funktionen eingebunden. Eine ist dabei besonders, da sie alles zusammenführt und die einzige ist, die direkt aufgerufen werden sollte:
```PHP
/**
     * @param String $moduleName String representation of the modules name
     * @param bool $checkSameUser You might want to check if user is the author e.g new article and edit old article
     * @param $creatorId Optional but needed when you pass checkSameUser as true
     * @return bool user permission
     */
    function checkPermission($moduleName, $checkSameUser, ?int $creatorId = null) {
		...
	}
```

Um ein bestehendes Recht zu prüfen, beispielsweise ob ein Nutzer einen Kommentar schreiben darf, ist also im Prinzip nur eine if-Abfrage beispielsweise zu Beginn eines Scripts notwendig:
```PHP
if(checkPermission("manageRights", true, false)) {
	//Program code to manage rights...
}
```

### 8.3.4 Erweiterbarkeit
Beim Erweitern des Rechtesystems um ein neues Recht sind zwei wesentliche Schritte zu beachten, da dies nicht über die grafische Benutzeroberfläche erfolgt:
1. Einpflegen eines neuen Rechts in Datenbank und GUI
2. Erweitern der Kontrollstruktur der Funktion checkPermission

**1. Einpflegen eines neuen Rechts in Datenbank und GUI**

Dazu sollte die Tabelle `clanms_rights` betrachtet werden. Hier wird einfach eine neue Zeile hinzugefügt. Für den weiteren Verlauf wird die hier automatisch zugewiesene `id` benötigt.

Weiterhin sollte in `clanms_group_has_rights` jeder Gruppe ein Wert zugewiesen werden. der Einfachheit halber kann hier für jede Gruppe der Wert 0 eingetragen (außer Grp.1 - Administrator, diese sollte direkt auf 100 gesetzt werden), und anschließend über die Admin-GUI eingestellt werden.

**2. Erweitern der Kontrollstruktur der Funktion checkPermission**

Um das neue Recht auch verwenden zu können, muss die Funktion checkPermission erweitert werden. Dazu wird die Eingangs in der Datenbank zugewiesene Rechte-Id benötigt. Die zu erweiternde Kontrollstruktur ist folgender switch:
```PHP
switch($moduleName) {
            case "newsblog":
                $rightsId = 1;
                break;
		.
                .
                .  

	    case "neuesRecht":
		$rightsId = 42;
		break;
```
Es wird also ein String eingefügt, der später als Parameter übergeben wird. Der Name ist frei wählbar, die Namensgebung sollte sich jedoch an den anderen Orientieren. Die `$rightsId` ist die Id, unter welcher dieses Recht in der Datenbank eingepflegt wurde.

Anschließend kann das neue Recht wie unter 8.3.3 beschrieben integriert werden.

# 9. Architekturentscheidungen
Dieses Kapitel bietet einen Einblick in die Entscheidungen, die im Laufe des Entwurfs von ClanMS getroffen wurden und soll diese Nachvollziehbar machen. Dazu werden x übergeordnete Fragestellungen betrachtet:
## 9.1 Verfügbarkeit und Verbreitung
Verschiedene Fragestellungen wie zum Beispiel "*Welche Programmiersprachen sollen verwendet werden?*" oder "*Auf welchem Betriebssystem läuft die Software?*" wurden zusammengefasst in: *Wie schaffen wir es, ClanMS für jeden zugänglich zu machen?*

**Relevante Einflussfaktoren**
- Betrieb der Software auf Webservern
- Einfacher Zugang zur Software
- Verlässlichkeit der Software und den zu Grunde liegenden Systemen
- Möglichkeit moderne Technologien einzusetzen

**Untersuchte Alternativen:**
- Nginx oder IIS als Webserver
- Entwicklung mit Laravel als Framework
- Verschiedene Lizenzmodelle
- Java Servlets, Python Webanwendung
- Verschiedene Datenbanksysteme


**Entscheidung:**

**Webserver, Programmiersprachen und Datenbank**: Prinzipiell soll ClanMS auf jedem Webserver einsatzfähig sein. Im Bezug auf die Entwicklung haben wir uns daher für einen Apache Webserver entschieden, da dieser frei verfügbar ist und den größten Marktanteil hat. So ist der Betrieb auf einer vielzahl von Webservern möglich. Die verbreiteste Methode, einen Apache Webserver einzurichten ist wohl über XAMPP. Vorteilhaft ist hier die Möglichkeit Apache auf allen gängigen Betriebssystemen einrichten zu können. Zu XAMPP gehören zusätzlich die Skriptsprache PHP, sowie (in der aktuellen Version) das Datenbanksystem MariaDB. Da die oben genannte Fragestellung die Zugänglichkeit behandelt, haben wir uns unter genannten Einflussfaktoren für die unserer Meinung nach simpelste Kombination entschieden:
- **Webserver**: Apache2, prinzipiell auch andere denkbar, für die Entwicklung jedoch aus genannten Gründen diese Entscheidung.
- **Entwicklungssprachen**: HTML, CSS, JS, PHP - keine zusätzliche Installation außer XAMPP notwendig, gängige Sprachen zur Webentwicklung, Unterstützung in allen Browsern auf allen Geräten.
- **Datenbank**: MariaDB, da diese in XAMPP integriert ist und auf MySQL basiert, also zur not auch (mit eventuell einigen Anpassungen) in andere Datenbanksysteme integriert werden kann.
- Als einzige **Ergänzung** zu JavaScript: Integration von jQuery, um die Entwicklungsarbeit an manchen Stellen zu erleichtern.

**Entwicklung mit einem Framework wie Laravel**: Auch wenn ein Framework viele Vorteile bietet, sollte ClanMS so einfach wie möglich gehalten werden, Entwickler mit unterschiedlichen Fähigkeiten haben so die gleichen Einstiegsvoraussetzungen und können ClanMS nach belieben erweitern und verändern. Wir haben uns gegen den Einsatz eines Frameworks entschieden, denn so kann jeder Entwickler mit einfachsten Mitteln an ClanMS arbeiten.

**Zugang und Lizenz**: ClanMS soll von jedem genutzt, erweitert und verändert werden können. Daher sichern wir als Projektteam uns keinerlei Rechte. Unsere Wahl ist hierfür die GNU-GPL v3. Zusätzlich verwenden wir Fremdsoftware, die unter GPL oder MIT veröffentlicht ist und frei verwendet werden darf.

## 9.2 Responsive Design und Bedienbarkeit
Eines der wichtigsten Ziele, wie auch in diesem Dokument mehrmals beschrieben, ist das Responsive Design. Die Seite soll also von Besuchern auf möglichst vielen verschiedenen Endgeräten betrachtet werden können und dabei eine vergleichbare User Experience bieten. Dazu wurden verschiedene Technologien betrachtet, einige Entscheidungen wurden jedoch im Laufe der Entwicklung getroffen.

**Relevante Einflussfaktoren**
- Software, Frameworks und ähnliches soll frei verwendet werden dürfen, kein Einsatz von proprietärer Software
- Prinzip "Mobile-First", Responsive Design muss im Mittelpunkt stehen
- Bedienbarkeit ist entscheidend

**Untersuchte Alternativen**
- CSS Framworks wie Skeleton, Bulma, Pure.css

**Entscheidung**:

**Bootstrap**: Dieses CSS-Framework ist für die Mobile-First Entwicklung konzipiert und eignet sich daher perfekt um der Anforderung nach einem Responsive Design gerecht zu werden. Zusätzlich ist Bootstrap Open-Source und weit verbreitet, was wiederum mit anderen im Projekt formulierten Anforderungen gut zusammen passt und sich so perfekt in das gesamte Konzept von ClanMS einfügt.

**SimpleMDE und ParseDown**: Um Texteingaben einfach formatieren zu können (und auch wieder formatiert auszugeben) fiel die Entscheidung auf diese beiden Open-Source Programme, überzeugt hat vor allem die einfache Integration und Bedienbarkeit.


# 10. Glossar

| Begriff | Beschreibung |
|:------------------:|--------------------------------|
| Bootstrap | Ein bereits vorhandenes und in die Webseite eingebundenes CSS Framework |
| bugfrei | ohne Programmfehler |
| Clan / Gilde | Eine organisierte Spielergemeinschaft bzw. -vereinigung |
| Client | Ein Endgerät, das Dienste von einem Webserver abruft |
| CSS | Cascading Style Sheet - Eine Sprache für die Gestaltung und Formatierung von HTML Inhalten |
| CMS | Content Management System - Eine Software, um gemeinschaftliche Inhalte wie Text oder Multimedia-Dokumente zu verwalten, dazu gehören die Erstellung, Bearbeitung, Organisation und Darstellung digitaler Inhalte. |
| DBMS | Datenbankmanagementsystem |
| GUI | Graphical User Interface - Grafische Benutzeroberfäche |
| Responsive webdesign | Die Gestaltung einer Webseite reagiert auf die jeweils benutzten Eigenschaften eines Endgerätes |
| Session | Eine zeitliche Interaktion zwischen einer Webseite und dem Anwender, der mindestens eine Seite geladen hat. Die Session speichert Informationen für einen bestimmten Zeitraum, zB Login-Information, damit die Daten nicht verloren gehen. |
| SWEP | Softwareentwicklungsprojekt, ein Modul der THM in Medieninformatik |
| Userstories | Eine Software-Anforderung oder kurze Beschreibung (Story) darüber, was ein Benutzer (user) von der Software erwartet. User Stories werden für agile Vorgehen eines Software-Projektes verwendet. |
| THM | Technische Hochschule Mittelhessen |