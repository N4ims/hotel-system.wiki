# Setup


## Datenbank

### Datenbanksystem installieren
Bitte downloaden und installieren sie das Datenbankmanagementsystem MariaDB und Benutzeroberfläche HeidiSQL.

Bitte wählen Sie die Version MariaDB Server 10.12.2 und das MSI Package und nutzen Sie dazu folgenden [Link](https://mariadb.org/download/?t=mariadb&p=mariadb&r=10.11.2&os=windows&cpu=x86_64&pkg=msi&m=hs-esslingen).


### Datenbankserver aufsetzen
Öffnen Sie HeidiSQL

### Datenbank einrichten
Öffnen Sie HeidiSQL und loggen Sie sich beim Datenbankserver ein.
Drücken Sie mit Rechtsklick auf den Datenbankserver und klicken Sie 'Datenbank erstellen'
Nennen Sie die Datenbank 'hotel-system' und klicken sie auf erstellen.
Drücken Sie mit Doppelklick auf die neu erstellte Datenbank. Eine Ansicht zum Ausführen von SQL Code sollte sich nun öffnen.



## Prototyp
### Repository laden
Öffnen Sie sich die IDE (Integrated Development Environment).
Dazu empfehlen wir [IntelliJ](https://www.jetbrains.com/idea/download/download-thanks.html?platform=windows&code=IIC)
Öffnen Sie IntelliJ und drücken auf 'Projekt erstellen mit VCS'
Wählen Sie als Versionskontrollsystem 'Git' aus und geben Sie diesen Link als Quelle an:
`https://github.com/N4ims/hotel-system.git`
Falls Ihnen angezeigt wird: 'SDK auswählen', so klicken Sie diesen Button und wählen die SDK Java17 SapMachine aus.


### Maven Plugin ausführen

# Beschreibung
Dieser Prototyp gibt den Benutzern des Systems die Möglichkeit eine neue Buchung anzulegen. Die Benutzer können in diesem Fall Admins sowie Rezeptionisten sein. Dies lässt daran erkennen, dass an der linken Navigationsleiste der Punkt "Mitarbeiter" fehlt, siehe Bedienungsanleitung. 

# Scope
# Mocking
Auf der ersten Seite dieses Mockups wird dem Benutzer eine Übersicht über alle freien Zimmer zum ausgewählten Zeitpunkt angezeigt. In der oberen Leiste lässt es sich nach verschiedenen Daten filtern. So hat der Benutzer die Möglichkeit in dem ersten Auswahlfeld die Zimmerart auszuwählen, für welche er eine Buchung vornehmen möchte. Neben an wählt er ein Check-in sowie ein Check-out Datum aus, sprich den Zeitraum zu welchem der Gast in dem Hotel übernachten möchte. Rechts davon kann der Benutzer nach freien beziehungsweise belegten Zimmern filtern. Die ausgewählten Zimmer werden in der graphischen Übersicht zusammengefasst. Beispielhaft wurde hier der Zeitraum vom 18.04.2023 bis zum 20.04.2023 ausgewählt, in welchem alle freien Zimmer angezeigt werden.<br>
Möchte der Benutzer eine neue Buchung hinzufügen, so muss er auf den Button "Buchung anlegen" in der rechten oberen Ecke drücken.
Dies bringt ihn auf die Seite, auf welcher er die Möglichkeit hat eine neue Buchung anzulegen.


Auf dieser Seite hat der Admin des Systems die Möglichkeit eine Buchung anzulegen. Auf der linken Navigationsleiste wird man durch ein Klick auf das jeweilige Wort auf die dazugehörige Seite navigiert. Rechts kann der Benutzer das Check-in sowie das Check-out Datum für die neue Buchung festlegen. Dies bedeutet, dass er entweder zwei Daten in dem Kalender anklickt oder in dem Feld Check-in sowie Check-out ein Datum hineinschreibt. Ebenso hat er die Möglichkeit den Raumtyp auszuwählen, in dem er auf das entsprechende Feld drückt. Diese beiden Prozesse sind nicht Bestandteil des UI Mockups. Weiter kann der Admin die Raumnummer, sowie die Anzahl der Erwachsenen und der Kinder bestimmen. Er hat zusätzlich die Möglichkeit ein Verpflegungspaket für den Gast anzugeben sowie ob und welches Weinpaket der Gast haben möchte. 
Dies beschreibt unsere Schnittstelle zu der Gruppe Merlot, die eine Software für ein Weingut entwickeln. Wenn man auf das Feld "Paket" drückt, dann erscheint ein Feld mit einer Auswahlseite, welchen Wein man bestellen möchte. Dies ist nicht Bestandteil des Mockups. Sobald der Admin die Buchung abgeschlossen hat, wird automatisch eine Mail an das Weingut geschickt, bei welchem das Hotel den entsprechenden Wein bestellt. Diese Mail beinhaltet den Wein der angefordert wurde, und den Zeitpunkt zu welchem der Wein benötigt wird, sprich das Anreisedatum des Gastes. Sobald das Weingut eine Nachricht vom Hotel mit dem georderten Wein erhalten hat, verschickt es den bestellten Wein zwei Tage vorm benötigten Zeitpunkt zum Hotel.
Im unteren Bereich muss der Admin den Vor- sowie Nachnamen des Gastes eintragen, sein Geburtsdatum, seine Handynummer, Emailadresse, und den Wohnort. Auf der rechten Seite kann er die passende Bezahlmethode für den Gast auswählen. Möchte er mit Paypal zahlen, sind bereits die Daten des Hotels angegeben, an wen der Gast das Geld schicken kann. Er könnte aber auch den QR Code scannen und erhält somit auch direkt gleich alle nötigen Informationen für die Zahlung. Eine andere Zahlungsmethode kann der Admin auwählen, indem er auf "Überweisung" beziehungsweise "Vor Ort" drückt. Über den Button "Als Zahlungsart festlegen" bestätigt der Benutzer das Systems, dass das die gewählte Zahlmethode vom Kunden ist.
Sind alle Daten vollständig, so muss der Admin zum Schluss noch auf den Button Buchung anlegen drücken. In diesem Moment wird die Buchung in das System hinzugefügt.