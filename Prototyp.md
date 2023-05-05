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
Im rechten Bereich der Seite ist eine Übersicht über alle freien Zimmer in dem Hotel dargestellt.
Über die obere Leiste hat der Benutzer die Möglichkeit nach verschiedenen Eigenschaften von den Zimmern zu filtern. Dies bedeutet, das er zwischen den verschiedenen Zimmertypen wechseln kann, indem er auf den Pfeil neben dem Wort "Einzelzimmer" drückt. Dieser Prozess ist nicht Bestandteil des UI Mockups. Über die Buttons, in welchen jeweils ein Datum eingetragen ist, kann der Benutzer den Zeitraum auswählen, in welchem er nach Zimmern suchen möchte. Auch hier dienen die Pfeile dazu den passenden Zeitraum auszuwählen. Dieser Prozess ist ebenfalls nicht Bestandteil des UI Mockups. Weiter gibt es den Button "frei". Über diesen kann der Benutzer sowohl nach freien, als auch belegten Zimmern in dem Hotel filtern. Drückt der Benutzer auf den Pfeil, wird er auf die Seite "Übersichtskalender frei Filter" geleitet. 
Oben in der Leiste befindet sich ein Feld namens "Suche nach Buchungs-ID". Wenn der Benutzer in jenes Feld eine Buchungs-ID eingibt, wird ihm das Zimmer, welches der Buchungs-ID zugeordnet ist, angezeigt. Dieser Prozess ist nicht Bestandteil des UI-Mockups. Rechts auf der Seite oben befindet sich ein Button mit einem Plussymbol. Wird dieses gedrückt, hat der Benutzer die Möglichkeit eine neue Buchung anzulegen. Der Benutzer wird auf die Seite "Buchung anlegen Paypal" navigiert.
Im unteren Bereich befinden sich verschiedene Jahre, mit der Vorauswahl 2023, was sich an dem blau hervorgehobenen Feld erkennen lässt. Unten drunter sind die verschiedenen Monate gelistet, mit der Vorauswahl April, ebenfalls blau hervorgehoben. Der ausgewählte Zeitraum lässt sich an den farblich hervorgehobenen Tage erkennen. Über diese drei beschriebenen Zeilen lässt sich ebenfalls, der Zeitraum bestimmen, in welchem der Benutzer des Systems nach einem Zimmer suchen möchte. Dies kann er über das Anklicken auf ein Jahr, Monat beziehungsweise Zahlen/Daten tun. Dieser Prozess ist nicht Bestandteil des UI Mockups.
Im linken unteren Bereich werden bei getroffener Auswahl an Zimmertyp, Daten und freiem Zustand, alle freien Zimmer angezeigt, die in diesem Zeitraum nicht belegt sind.


Auf dieser Seite hat der Admin des Systems die Möglichkeit eine Buchung anzulegen. Auf der linken Navigationsleiste wird man durch ein Klick auf das jeweilige Wort auf die dazugehörige Seite navigiert. Rechts kann der Benutzer das Check-in sowie das Check-out Datum für die neue Buchung festlegen. Dies bedeutet, dass er entweder zwei Daten in dem Kalender anklickt oder in dem Feld Check-in sowie Check-out ein Datum hineinschreibt. Ebenso hat er die Möglichkeit den Raumtyp auszuwählen, in dem er auf das entsprechende Feld drückt. Diese beiden Prozesse sind nicht Bestandteil des UI Mockups. Weiter kann der Admin die Raumnummer, sowie die Anzahl der Erwachsenen und der Kinder bestimmen. Er hat zusätzlich die Möglichkeit ein Verpflegungspaket für den Gast anzugeben sowie ob und welches Weinpaket der Gast haben möchte. 
Dies beschreibt unsere Schnittstelle zu der Gruppe Merlot, die eine Software für ein Weingut entwickeln. Wenn man auf das Feld "Paket" drückt, dann erscheint ein Feld mit einer Auswahlseite, welchen Wein man bestellen möchte. Dies ist nicht Bestandteil des Mockups. Sobald der Admin die Buchung abgeschlossen hat, wird automatisch eine Mail an das Weingut geschickt, bei welchem das Hotel den entsprechenden Wein bestellt. Diese Mail beinhaltet den Wein der angefordert wurde, und den Zeitpunkt zu welchem der Wein benötigt wird, sprich das Anreisedatum des Gastes. Sobald das Weingut eine Nachricht vom Hotel mit dem georderten Wein erhalten hat, verschickt es den bestellten Wein zwei Tage vorm benötigten Zeitpunkt zum Hotel.
Im unteren Bereich muss der Admin den Vor- sowie Nachnamen des Gastes eintragen, sein Geburtsdatum, seine Handynummer, Emailadresse, und den Wohnort. Auf der rechten Seite kann er die passende Bezahlmethode für den Gast auswählen. Möchte er mit Paypal zahlen, sind bereits die Daten des Hotels angegeben, an wen der Gast das Geld schicken kann. Er könnte aber auch den QR Code scannen und erhält somit auch direkt gleich alle nötigen Informationen für die Zahlung. Eine andere Zahlungsmethode kann der Admin auwählen, indem er auf "Überweisung" beziehungsweise "Vor Ort" drückt. Über den Button "Als Zahlungsart festlegen" bestätigt der Benutzer das Systems, dass das die gewählte Zahlmethode vom Kunden ist.
Sind alle Daten vollständig, so muss der Admin zum Schluss noch auf den Button Buchung anlegen drücken. In diesem Moment wird die Buchung in das System hinzugefügt.