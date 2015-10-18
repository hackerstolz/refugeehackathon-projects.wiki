##Name: 
GetConnected

##Labels: 
Community, Hobby, Freizeit

##Status: 
Ein Prototyp des Frontends wurde mit AngularJS als Webapplikation umgesetzt. Darüber hinaus existiert prototypisch ein Node.js-Backend mit MongoDB-Datenbank. Auf beiden Seiten fehlen noch essentielle Features wie User-Registrierung, GPS-Ortung etc. Darüber hinaus sollte die Webapplikation schließlich auch noch z.B. via Apache Cordova als Mobile App zur Verfügung gestellt werden.

##Beschreibung:
Wir entwickeln eine Plattform/App, auf der Locals und Refugees mithilfe einer "GPS-Distanzfunktion" die Leute in ihrer unmittelbaren Nähe kontaktieren können, mit denen sie sich zum Beispiel für gemeinsame Hobbies treffen können.

##Webseite:
**TODO**

##Codeverwaltung:
https://github.com/danielappelt/getconnected

##Kommunikation:
https://refugeehacks.slack.com/messages/getconnected/

##Technologie:
* Node.js
* AngularJS
* Twitter Bootstrap
* MongoDB (mongoose)
* Spaß

##Ansprechpartner:
Florian (florian.nowack@gmx.de), Lukas, Daniel, Lisa, Michael

##Wir brauchen/ Wir suchen:
* Frontend-Entwickler
* Backend-Entwickler (MongoDB / Node.js)

##Details:
**1) eine Registrierung ist notwendig, Angaben sind:**
* Name (Nickname, Vorname, etc.)
* Hobbies (3 Hauptgebiete z.B. Sport, Essen/Trinken und Lesen/Quatschen)
* Alter *optional
* Geschlecht *optional
* Refugee/Local
* Sprache/Land
* Bild kann hochgeladen werden, ansonsten werden Symbole zu den Hobbies dargestellt 

**2) Sortierung nach obrigen Angaben sowie Online-Status (Filter)**
* bei keiner Sortierung werden alle Ergebnisse angezeigt 

**3) Sortierung erst nach Thema dann nach Distanz (keine Zahlangabe)**

**4) Optionen:**
* Profil anklicken
* direkt schreiben

**5) Chatoptionen:**
* Bilder/Videos/Links/Sprachnachrichten/Lokalisierung (evtl. mit Karte) verschicken
* Block- sowie Meldeoption
* Smilies
etc....

**6) Bewertungsoption:**
Man kann Kommentare zu Leuten schreiben (wie "cooler Typ, weil...")


## Im Folgenden werden die einzelnen Fenster beschrieben:

**Landing Page:**
* Menüleiste mit der Auswahl: Favoriten, Nachrichten, Einstellungen, Online/Offline
* ausklappbarer Filter links
* Profilbilder im "Gitter"

**Profilfenster:**
* mittig der Name
* darunter rechts das Bild und links die Angaben inkl. einer "über mich" Rubrik
* Nachrichtenfenster
* Block- und Meldfunktion (nur möglich nach Kontakt)
* Kommentare
* Kommentar schreiben (nur möglich nach Kontakt)

**Chatfenster:**
* Menüleiste für Bilder, Videos, Links, Lokalisierung etc.
* Nachrichten (wie WhatsApp) mit Zeit und Name
* Textfeld

**Nachrichten(übersichts)fenster:**
* links Profilbilder
* rechts letzte Nachricht

**Einstellungen:**
* Privatssphäre (z.B. Distanz anzeigen lassen / oder nicht, Profil löschen...)
* Lautstärke / Benachrichtigungen
* Hilfe
* Freunde einladen / vorschlagen

##Mockup

![Home Screen](https://raw.githubusercontent.com/danielappelt/getconnected/master/template_images/Get%20Connected1.jpg)

![Profilbild](https://github.com/danielappelt/getconnected/blob/master/template_images/Get%20Connected%20Profil.jpg?raw=true)
