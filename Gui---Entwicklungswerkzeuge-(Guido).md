

#Grafische Benutzeroberfläche (GUI)#

Die grafische Benutzeroberfläche ist eine Kernanforderung an die Benutzbarkeit der Software. Sie soll das Programm für die Zielgruppe möglischst einfach bedienbar machen und dennoch anschaulich den vollen Funktionsumfang der Software abbilden. Besonderes Augenmerk liegt auf der vollständigen Nutzbarkeit von Text-to-Speech und Speech-to-Text.

##Allgemeines zur grafischen Benutzeroberfläche

Kernelement der GUI wird das Frage-stellen-Fenster und Frage-beantworten-Fenster sein. In diesem werden die Frage und die dazugehörigen Bilder und Antworten gezeigt. Es gibt ein Textfeld im unteren Bereich um auf die gestellte Frage zu antworten oder nochmals nachzufragen. Die Bilder lassen sich über Wischgesten durchblättern.

Beim ersten Start der App erscheint ein Loginfenster. Innerhalb dieses Fensters kann man sich einen Account über eine Registrieren-Schaltfläche anlegen oder sich direkt über ein vorhandenes Facebook-Konto anmelden. Bei Anmeldung via Facebook wird man zusätzlich aufgefordert einen Benutzernamen festzulegen. Ansonsten erfolgt diese Festlegung bei der Registrierung. Die ingegebenen Daten können später noch in den Einstellungen geändert werden und das Profil gelöscht werden.

An den Abschluss der Anmeldung erfolgt die Auswahl der Nutzergruppe. Hier kann man sich nun als "Blinder" oder "Helfender" einordnen. Danach wird ein der Nutzergruppe angepasstes Fenster angezeigt. Hier wird den Blinden die Möglichkeit gegeben Fragen zu stellen und Bilder aufzunehmen und die Antworten auf ihre Fragen einzusehen. Bei den Helfenden werden dagegen nur unbeantwortete Fragen angezeigt und ihre zuletzt Beantworteten.

Über die App hinaus werden Pushbenachrichtigungen mit den Nutzergruppen entsprechenden Texten bei Neuigkeiten angezeigt.

##Details zur Benutzeroberfläche

###Gestaltung

Das Design der App wird möglichst einfach und mit hohen Kontrasten gehalten, um eine Nutzung für Blinde und Sehbeeinträchtigten möglichst leicht zu gestalten. Weiterhin werden die Anzahl der Buttons niedrig gehalten und Felder in ausreichender Größe angelegt.

###Frage-stellen-Fenster

Möchte der Nutzer eine Frage an die Helfenden stellen, so findet er im oberen Bereich des Fensters die Möglichkeit eine Frage einzugeben. Direkt darunter liegt der Button für die Fotoaufnahme und unter ihm eine kleine Vorschau der bereits erstellten Fotos. Der letzte Button schickt die Frage ab.

###Frage-beantworten-Fenster

Hier werden im oberen Bereich die Frage und Bilder, welche alle durch Wischgesten durchblätterbar sind, angezeigt. Im unteren Bereich ein Textfeld und ein Senden-Button

###Antworten-einsehen-Fenster

In diesem Fenster werden die gestellten Fragen und die dazugehörigen Antworten angezeigt werden. Den Blinden wird hier die Möglichkeit gegeben die Fragen zu löschen. Den Helfenden ihre Antwort zu löschen.

###Profil

Hier werden alle persönlichen Daten des Nutzers angezeigt. Sie lassen sich auch ändern oder komplett löschen. 

###Menü

Das Menü wird ähnlich wie eine Sitebar ausklappbar sein und gibt den Nutzern die Möglichkeit zu allen Fenstern zu springen.




#Produktumgebung#

Das Produkt ist sowohl im Browser, unabhängig des Betriebssystem des Hosts, als auch auf Android- und iOS-Geräten ausführbar.

#Arbeitswerkzeuge#

Die Software wird in JavaScript entwickelt und mittels HTML und CSS graphisch dargestellt. Die Software soll sowohl auf Android als auch iOS lauffähig sein. Dies wird garantiert durch das JavaScript Framework Meteor, welches alle benötigten Bibliotheken mitliefert. Die Nutzung gerätespezifischer APIs wird durch PhoneGap gewährleistet.

##Atom

Dient als Entwicklungsumgebung für HTML, CSS, JavaScript.

Durch die enorme Erweiterbarkeit besonders auf unsere Anforderungen mit Meteor anpassbar.

In Atom werden folgende Packages verwendet:
- Meteor API:
      Fügt Atom die Fähigkeit zur Syntax-Highlighting, Autovervollständigung, Codebausteine zu verwenden hinzu.
- Meteor Helper
      Durch dieses Package kann Meteor direkt aus Atom gestartet und benutzt werden.

##Meteor Web Framework

Basierend auf Node.js.

Erlaubt schnelles Entwickeln von Protypen und Cross-Platform-Entwicklung.

Funktionen zur Simulation integriert.

Innerhalb des Meteor Web Frameworks werden folgende Packages genutzt:


- accounts-facebook: Ermöglicht den Login via Facebook
- accounts-password: Ermöglicht sicheren Login mit Hilfe von Passwörtern
- accounts-ui: Bietet ein vorgefertigtes Loginfenster
- accounts-ui-unstyled: Bietet ein Loginfenster ohne CSS-Formatierung
- alanning:roles: Dient zur Erstellung von Rollen bzw. Nutzergruppen
- autopublish: Freigabe der Datenbank
- insecure: Erlauben von allen Datenbankzugriffen
- iron:router: Dient der Weiterleitung zu anderen Templates und Seiten
- materialize: Leicht erstellbares Materialdesign
- mdg:camera : Diese API erlaubt das einfache nutzen der Kamera
- meteor-platform: Grundgerüst für weitere Entwicklungen
- moment: Dient dem Parsen, Validieren, Manipulieren und Formatieren von Zeiten bzw. Zeitpunkten
- mongo: Dahinterliegende Datenbank
- raix:push: Pushbenachrichtungen für iOS, Android und Browser
- underscore: Vereinfacht die Bearbeitung von Arrays, Funktionen und Objekten
- underscore-string: Fügt die Fähigkeit der String-Manipulation zu Javascript hinzu


##GitHub

Wird von uns zur Verwaltung des Programmcodes verwendet.

Hilft der Synchronisation innerhalb des Teams.

Das Projekt ist unter https://github.com/tuiSSE/sighty einsehbar.

##GitHub-Wiki

Wird zur Dokumentation der Software genutzt.

##PhoneGap

Bietet uns die Möglichkeit Sighty, die standardisierten Schnittstellen der verwendeten Plattformen nutzen zu lassen.

##Visual Paradigm

Zur Entwicklung von UML-Diagrammen

##Adobe Photoshop CS4

Zur Erstellung der Icons und Mockups

##Trello

Zur Unterstützung von Scrum

Bietet die Möglichkeit als Bugtracker und Diskussionsforum

##OwnCloud

zur Synchronisation von Quellcode unabhängiger Dateien

##Instant Messenger

Zur kurzen und schnellen Rücksprachen werden Instant Messenger persönlicher Präferenzen genutzt

##Email

Emails werden für die Kommunikation in der Gruppe und mit dem Auftraggeber genutzt. Die Kommunikation in der Gruppe erfolgt über eine dafür angelegte Mailingliste
