

Grafische Benutzeroberfläche (GUI)

Die grafische Benutzeroberfläche ist eine Kernanforderung an die Benutzbarkeit der Software. Sie soll das Programm für die Zielgruppe möglischst einfach bedienbar machen und dennoch anschaulich den vollen Funktionsumfang der Software abbilden. Besonderes Augenmerk liegt auf der vollständigen Nutzbarkeit von Text-to-Speech und Speech-to-Text.

    Allgemeines zur grafischen Benutzeroberfläche

Kernelement der GUI wird das Frage-stellen-Fenster und Frage-beantworten-Fenster sein.

// to be continued tomorrow

Produktumgebung

Das Produkt ist sowohl im Browser, unabhängig des Betriebssystem des Hosts, als auch auf Android- und iOS-Geräten ausführbar.

Arbeitswerkzeuge

Die Software wird in JavaScript entwickelt und mittels HTML und CSS graphisch dargestellt. Die Software soll sowohl auf Android als auch iOS lauffähig sein. Dies wird garantiert durch das JavaScript Framework Meteor, welches alle benötigten Bibliotheken mitliefert. Die Nutzung gerätespezifischer APIs wird durch PhoneGap gewährleistet.

Atom

    Dient als Entwicklungsumgebung für HTML, CSS, JavaScript
    Durch die enorme Erweiterbarkeit besonders auf unsere Anforderungen mit Meteor anpassbar

    In Atom werden folgende Packages verwendet:
    Meteor API:
      Fügt Atom die Fähigkeit zur Syntax-Highlighting, Autovervollständigung, Codebausteine zu verwenden hinzu.
    Meteor Helper
      Durch dieses Package kann Meteor direkt aus Atom gestartet und benutzt werden.

Meteor Web Framework

    Basierend auf Node.js.
    Erlaubt schnelles Entwickeln von Protypen und Cross-Platform-Entwicklung.
    Funktionen zur Simulation integriert.

    Innerhalb des Meteor Web Frameworks werden folgende Packages genutzt:
    meteor-platform: Grundgerüst für weitere Entwicklungen
    mongo: Dahinterliegende Datenbank
    autopublish: Freigabe der Datenbank
    insecure: Erlauben von allen Datenbankzugriffen
    iron:router: Dient der Weiterleitung zu anderen Templates und Seiten
    raix:push: Pushbenachrichtungen für iOS, Android und Browser
    accounts-ui: Bietet ein vorgefertigtes Loginfenster
    accounts-password: Ermöglicht sicheren Login mit Hilfe von Passwörtern
    accounts-facebook: Ermöglicht den Login via Facebook
    accounts-ui-unstyled: Bietet ein Loginfenster ohne CSS-Formatierung
    alanning:roles: Dient zur Erstellung von Rollen bzw. Nutzergruppen
    underscore: Vereinfacht die Bearbeitung von Arrays, Funktionen und Objekten
    underscore-string: Fügt die Fähigkeit der String-Manipulation zu Javascript hinzu
    mdg:camera: Diese API erlaubt das einfache nutzen der Kamera
    moment: Dient dem Parsen, Validieren, Manipulieren und Formatieren von Zeiten bzw. Zeitpunkten
    materialize: Leicht erstellbares Materialdesign

GitHub

    Wird von uns zur Verwaltung des Programmcodes verwendet.
    Hilft der Synchronisation innerhalb des Teams.
    Das Projekt ist unter https://github.com/tuiSSE/sighty einsehbar.

GitHub-Wiki

    Wird zur Dokumentation der Software genutzt.

PhoneGap

    Bietet uns die Möglichkeit Sighty, die standardisierten Schnittstellen der verwendeten Plattformen nutzen zu lassen.

Visual Paradigm

    zur Entwicklung von UML-Diagrammen

Adobe Photoshop CS4

    zur Erstellung der Icons und Mockups

Trello

    zur Unterstützung von Scrum
    bietet die Möglichkeit als Bugtracker und Diskussionsforum

OwnCloud

    zur Synchronisation von Quellcode unabhängiger Dateien
