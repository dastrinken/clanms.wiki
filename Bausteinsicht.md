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