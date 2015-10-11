# Name: Share Your Hobby
##### Labels: Community, Hobby, Freizeit
#### Status: Idee 
#### Beschreibung:
Share Your Hobby soll eine Website und App werden, mit der Flüchtlinge ihr Hobby auswählen und gleiche Leute in der Umgebung finden können. Wichtig hierbei ist, dass die Plattform nicht nur von Flüchtlingen genutzt werden soll, um den Gedanken der Integration mit einzubringen. 

#### Webseite: 
Upcoming: http://shareyourhobby.net
#### Codeverwaltung: 
Git, voraussichtlich bei GitLab (zwecks private Repo)
#### Kommunikation:
Besser noch offen
#### Technologie: 
##### Client
Web: AngularJS, HTML5
Apps: Cordova

##### Server
* .NET WebApi
* C#
* ggf. Host auf Azure 
* ggf. Verbindung mit einem IdentityServer (Die Idee von [helperauth](https://github.com/hackerstolz/refugeehackathon-projects/wiki/Projekt:-helperauth) klingt interessant)
* Auth mit OAuth2, Resource Owner

#### Ansprechpartner:

* [Stefan Riedinger](http://www.stefan-riedinger.de/)
* [Manuel Rauber](https://github.com/ManuelRauber)

#### Wir brauchen/ Wir suchen:

* Gerne jemand mit einem Auge für's Design :)

#### Ähnliche Projekte:
-

#### Details:
Share your Hobby soll Menschen zusammenbringen, die das gleiche Hobby haben. Speziell für die Flüchtlingssituation soll die App einen sehr einfaches On-Boarding haben:

* Es soll keine Registrierung oder Login notwendig sein, um die App zu nutzen. 
* Die Auswahl der Hobbies soll über Bilder oder Piktogramme geschehen.
* Die App soll sowohl im Web als auch als Android, iOS und Windows Phone Variante zum Download zur Verfügung stehen.
* Mehrsprachigkeit (ideal natürlich auch RTL)

Als Benutzer der App hat man mehrere Möglichkeiten:

1. Anlegen eines Events. Im Sinne von "Morgen Nachmittag um 15 Uhr treffen wir uns zum Fußballspielen." 
2. Ansehen von Events in seiner Umgebung.
3. Suchen nach Events (oder Personen) mit meinen Hobbies.

In der App gibt es in einem Bereich "Profil" die Möglichkeit, persönliche Daten zu hinterlegen (Nickname, eventuell Bild. Bewusst weder Geschlecht, noch Alter oder kulturelle Hintergründe um keine Hürden zu legen (Im Sinne von: "Ich bin 35 Jahre alt, aber bei dem Event morgen spielen nur 18-jährige Fußball. Da gehe möchte ich lieber nicht stören")) oder sein Profil zu persistieren per Anlegen eines echten Accounts mit Benutzername und Passwort.

In einer ersten Phase (Vorarbeit/Hackathon) sollen die grundlegenden Dinge implementiert werden:

* WebAPI mit Benutzern, Events, Umgebungssuche
* App-Build mit Gulp und den Zielplattformen Android, iOS und Windows Phone mit Cordova
* Nutzen der bereitgestellten WebAPIs

Ideen für später:

* Routen-Anzeige (Wie komme ich zum Event)
  * Mit Link auf z.B. Deutsche Bahn 
* Push für neue Events in meiner Nähe
* ...