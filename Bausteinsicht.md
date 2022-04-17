## 5.1 Bausteinsicht Verfeinerungsebene 1

ClanMS zerfällt im wesentlichen in 3 Subsysteme, die gestrichelten Pfeile stellen Abhängigkeiten der Subsysteme untereinander dar.  

![Bausteinsicht Ebene 1](https://github.com/dastrinken/clanms/blob/main/ressources/documentation/ClanMS-Bausteinsicht%20Ebene%201.jpg)  
Bausteinsicht Ebene 1

| Subsystem | Beschreibung |
|:---------:|-----------------------------------------|
| System | Stellt die Datenbankverbindung her und ermöglicht das Registrieren und Anmelden von Nutzern |
| Content | Dient der Darstellung allem, dem Nutzer sichtbaren, Seiteninhalts.   |
| Admin | Dient der Verwaltung aller Seiteninhalte | 

### 5.1.1 Blackbox-Beschreibung Core
| Bezeichnung | Bedeutung |
|:-----------:|-----------|
| Name | System | 
| Zweck & Verantwortlichkeit | Bereitet alle Zugriffe auf die Datenbank vor. Verantwortet die Abwicklung der Anmeldung, Registrierung und Profilbearbeitung. |
| Schnittstellen | Ausgehend: Liefert anderen Komponenten Datenbankverbindung mittels Funktion connect_DB(). |
| Code-Artefakte | Code liegt in /System und Unterordnern |
| Erfüllte Anforderungen | Umfasst unter anderem User Stories 1.6, 2.3 und 2.6 |
| Variabilität |  |



### 5.1.2 Blackbox-Beschreibung Content
| Bezeichnung | Bedeutung |
|:-----------:|-----------|
| Name | Content | 
| Zweck & Verantwortlichkeit | Verantwortet das Auslesen und die Darstellung der dem Nutzer sichtbaren Module und derer Inhalte |
| Schnittstellen | Eingehend: Von System, zwecks Datenbankverbindung. Datenbank, zwecks anzuzeigender Inhalte. Ausgehend: Zu Admin, zwecks Nutzerinformationen |
| Code-Artefakte | Code liegt in /Content und Unterordnern |
| Erfüllte Anforderungen| Anzeige diverser Seiteninhalte |
| Variabilität | |


### 5.1.3 Blackbox-Beschreibung Admin
| Bezeichnung | Bedeutung |
|:-----------:|-----------|
| Name | Admin | 
| Zweck & Verantwortlichkeit | Verantwortet das Verwalten der Seiteninhalten  |
| Schnittstellen | Eingehend: Von System, zwecks Datenbankverbindung. Datenbank, zwecks Lesen von Datenbankeinträgen. Ausgehend: Datenbank, zwecks schreiben von Datenbankeinträgen |
| Code-Artefakte | Code liegt in /Admin und Unterordnern |
| Erfüllte Anforderungen | Verwaltung aller Seiteninhalte |
| Variabilität | |

## 5.2 Bausteinsicht, Verfeinerungsebene 2
### 5.2.1 Beschreibung Core
Core beschreibt den Kern des Systems, also die Dateien die die Basis des Systems bilden und alle anderen, dem Nutzer zugerichteten, Inhalte einbindet.  
 
Dateien die zu dem Core gehören sind:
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
| Entwurfsentscheidungen | Alle beinhalteten Module wurden bewusst einheitlich nach dem gleichen Schema gebaut siehe 5.2.2.1 |

![Bausteinsicht Content](https://github.com/dastrinken/clanms/blob/main/ressources/documentation/clanms_baustein%20content)
#### 5.2.2.1 Blackbox-Beschreibung
Da die, in Content liegenden, Blackboxen nach dem gleichen Schema gebaut wurden und sich in der grundliegenden Funktionalität sehr ähneln, wird hier exemplarisch nur eine Blackbox beschrieben, hier der Newsblog.
 
| Bezeichnung | Bedeutung |
|:-----------:|-----------|
| Name | Newsblog | 
| Zweck & Verantwortlichkeit | Verantwortet das Darstellen der Newsbeiträge |
| Schnittstellen | Eingehend: Von System, zwecks Datenbankverbindung. Datenbank, zwecks Lesen von Datenbankeinträgen.  |
| Code-Artefakte | Code liegt in /Content/Newsblog und Unterordnern |
| Erfüllte Anforderungen | Anzeige von Blogeinträgen und Kommentarfunktion |
| Variabilität | |

![Whitebox component content](https://github.com/dastrinken/clanms/blob/main/ressources/documentation/ClanMS-Bausteinsicht%20content-component.jpg)


### 5.2.3 Whitebox-Sicht Admin
| Bezeichnung | Bedeutung |
|:-----------:|-----------|
| Whitebox zu | Admin |
| Übersichtsdiagramm| Siehe unten |
| Lokale Beziehungen und Abhängigkeiten | Abhängigkeit von Core, zwecks Datenbankzugriff|
| Entwurfsentscheidungen | Anders als bei Modulen von Content können Module unabhängig von Core dargestellt werden. Die Module wurden ebenfalls bewusst einheitlich nach dem gleichen Schema gebaut siehe 5.2.3.1 |

![Bausteinsicht Admin](https://github.com/dastrinken/clanms/blob/main/ressources/documentation/ClanMS-Bausteinsicht%20admin.jpg)

#### 5.2.3.1 Blackbox-Beschreibung
Analog zu Content wurden auch die, in Admin liegenden, Blackboxen nach dem gleichen Schema gebaut und ähneln sich in ihrer Funktionalität. Daher wird auch hier nur eine Blackbox exemplarisch beschrieben, hier die Verwaltung des Newsblogs.

| Bezeichnung | Bedeutung |
|:-----------:|-----------|
| Name | Newsblog | 
| Zweck & Verantwortlichkeit | Verantwortet die Darstellung aller Blogeinträge als Übersicht und das Verwalten (Erstellen, Bearbeiten, Löschen) von Blogeinträgen |
| Schnittstellen | Eingehend: Von System, zwecks Datenbankverbindung. Datenbank, zwecks Lesen von Datenbankeinträgen. Ausgehend: Datenbank, zwecks Schreiben von Datenbankeinträgen |
| Code-Artefakte | Code liegt in /Admin/Newsblog und Unterordnern |
| Erfüllte Anforderungen | Anzeige von Übersich von Blogeinträgen, Verwalten von Blogeinträgen und Anzeige/Verwaltung von Kommentaren |
| Variabilität | |

![Bausteinsicht Whitebox- component admin](https://github.com/dastrinken/clanms/blob/main/ressources/documentation/ClanMS-Bausteinsicht%20admin-component.jpg)

## Bootstrap
Um das Ziel des Responsive Designs leichter zu erreichen, haben wir uns dafür entschieden das Bootstrap Framework zu verwenden. Bootstrap ermöglicht es mittels Inline CSS schnell responsive Webseiten zu bauen.

# 7. Verteilungssicht

Diese Sicht beschreibt den Betrieb von ClanMS. Als großteils in PHP entwickelte Webanwendung, verteilt sich die Anwendung auf den Clientseitigen Webbrowser und den serverseitigen Webserver mit Datenbank.

Client-Randbedingungen:
* Webbrowser
* Internetanbindung

Webserver-Randbedingungen:
* PHP 7,x oder neuer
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

### 7.1.2 Verteilungsartifakte
| Verteilungsartifakt | Baustein (aus Bausteinsicht)|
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

# 4. Lösungsstrategie

_-> nicht die Qualitätsziele,_
_stattdessen: oberflächliche Beschreibung der Anwendung(technisch), welche Technologien werden verwendet?_
_Linux Anwendung mit normalen Webserver mit Datenbank in PHP, mit Bootstrap_
_-> beschreibung der Technologie_
_DB: SQL (Maria DB)_
_Apache Webserver,_


### 4.1 Einstieg in die Lösungsstrategie


Clan MS ist ein CMS, eine Software für Clans und Gilden, um Content auf Webseiten zu verwalten.

Für die Erstellung der Webseite wird ein Linux Webserver mit einer Datenbank in PHP benötigt.
Die Datenbank ist die Voraussetzung für den Webseitenbetreiber, um Inhalte darin zu speichern und zu verwalten.
Der Webseitenbetreiber setzt Clan MS inklusive Datenbank auf einem Apache Webserver auf und kann Inhalte durch die Admin-GUI ohne jegliche Programmierkenntnisse verwalten.
Mit Hilfe von Bootstrap wird die Struktur und Darstellung der Inhalte definiert.
  
Folgend eine kurze Beschreibung der verwendeten Technologien, dies wird in [Kapitel 9 Architekurentscheidungen](https://github.com/dastrinken/clanms/wiki/Architektur-der-Software#9-architekturentscheidungen) weiter ausgeführt.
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
| Parsedown | Ein PHP Open-Source Markdown Parser, ermöglicht die Ausgabe von Markdown formatiertem Text. |


### 4.2 Der Aufbau der Homepage


| Bezeichnung Akteur / System |                                                                             Beschreibung                                                                            |
|:---------------------------:|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| Besucher                    | Besucher fordert Homepage an und bekommt diese vom System geliefert.                                                                                                |
| Admin                       | Administratoren haben die Möglichkeit Änderungen am laufenden System vorzunehmen. Beispiel: Änderungen am Design, Module hinzufügen/entfernen, Datenbank verwalten. |
| Admin-GUI                   | Schnittstelle zwischen Administrator und System                                                                                                                     |
| Homepage                    | System bestehend aus einzelnen Teilmodulen.                                                                                                                         |
| Datenbank                   | Datenbanksystem zur Verwaltung von Nutzer- und Systemdaten.                                                                                                         |
| Bootstrap                   | Liefert Designinformationen, Layout und JavaScript-Komponenten.                                                                                                     |