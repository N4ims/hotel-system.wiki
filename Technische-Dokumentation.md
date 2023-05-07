### Einführung
### Architektur 
#### Beschreibung
Der Prototyp ist eine JavaFx Anwendung und folgt der Model-View-Controller Architektur. Diese ist in etwas abgewandelter Form implementiert: Im Paket "views" gibt es Views, die durch .FXML Dateien beschrieben werden, im Paket "controller" Controller die die Logik der Views bereitstellen. Im Paket "entities" liegen Entitätsklassen, die Datenbankentabellen in Java abbilden und ergänzt werden durch einen BookingDataService im Paket "persistence", der die Abfragelogik bereitstellt. Zusammen bilden die Entitätsklassen und der BookingDataService die "Model" Komponente, auch wenn sie im Quellcode nicht so genannt wird, sondern aufgeteilt in "entities" und "persistence" ist.

#### Technologien
* Programmiersprache: Java 17 SapMachine LTS (Long term support)
* UI: JavaFX (Framework zur Erstellung von GUI gestützten Java Applikationen)
* Build-Management-Tool: Apache Maven (Zur Verwaltung von Dependencies und Building der Applikation)
* Unit-Testing: JUnit 5 (Unit Testing Framework), Mockito (Mocking von Objekten und Methoden)
* Persistenz: Hibernate als JPA Implementation
* Datenbank: MariaDB Windows Server


### Programmablauf
Der Prototyp wird durch das Ausführen des Maven Plugins "javafx:run" und dem Laden der Klasse "MainApplication" gestartet. Die Startklasse wird, genau wie die Dependencies in der "pom.xml" definiert. Beim Starten der Applikation wird durch den FXML Loader zuerst eine Stage (das Fenster der UI) und danach eine Scene mit dem FXML View "overviewCalenderView" geladen. Gleichzeitig wird zur Localisation ein ResourceBundle geladen. Ist dies erledigt wird die Applikation und der View angezeigt.

Dem in einer .fxml Datei spezifizierte View wird mit dem Attribut fx:controller eine Instanz des dazugehörigen "OverviewCalenderController", die wiederum von der Oberklasse "BasicController" erbt, zugewiesen. Dieser Controller stellt Logik bereit und steuert die Komponenten des Views. Indem man den Kompontenten in der .fxml Datei ein Attribut fx:id="<id>" zuweist, kann man auf diese mithilfe der Annotation @FXML als Variable speichern und auf diese zugreifen.
> Wenn man den SceneBuilder zur Erstellung der GUI benutzt ist Folgendes zu beachten:
Wenn man die ID einer Komponente im SceneBuilder in den "Properties" definiert, so ist diese nicht im Controller ansprechbar. Dies kann zu Verwirrung und dem langen Suchen des Fehlers führen, da die geworfene LoadException sehr generisch ist. Um dies zu verhindern, muss man in der .fxml Datei statt dem generierten Attribut "id" das Attribut "fx:id" verwenden.

Wenn man beim geladenen View "OverviewBookingView" nun auf den Button "Buchung anlegen" drückt, so wird die eine Scene mit dem View "BookingCreationView" generiert und die in der stage angezeigt. In diesem View befindet sich nun die Hauptfunktionalität des Prototypen. 

Dem Nutzer werden im View verschiedenste Eingabe- und Auswahlfelder angezeigt.
Beim Laden des Views werden in der "initialize()" Methode des Controllers "BookingViewControllers" handler für die UI Komponenten gesetzt und für die Auswahlfelder "Zimmertypen" und "Verpflegungstypen" die verfügbaren Typen aus der Datenbank geladen. Das Laden der Komponenten geschieht durch den "ContentLoader".
Die Datenbankzugriffe geschehen durch den "BookingDataService", von dem beim Erstellen des View eine Instanz generiert wird. 

Der Nutzer kann nun jeweils einen Zimmer- und Verpflegungstypen für die Buchung auswählen. Wählt er einen ein Check-In Datum, ein Check-Out Datum und einen Zimmertypen aus, so werden aus der Datenbank alle Zimmer vom ausgewählten Zimmertypen geladen und als Auswahlmöglichkeiten in die ChoiceBox "Zimmer" geladen, die in diesem Zeitraum noch komplett frei sind, bei denen also kein Tag im Zeitraum bereits verbucht ist.
Wechselt man Check-In Datum, Check-Out Datum oder Zimmertyp, so werden erneut freie Zimmer aus der Datenbank geladen und die Auswahlmöglichkeiten der ChoiceBox "Zimmer" aktualisiert. 

Um die Typen nutzerfreundlich in den ChoiceBoxes darzustellen zu können, wird der jeweiligen ChoiceBox ein String- bzw. EntityConverter hinzugefügt, der die Objekte in ChoiceBoxen in übersichtliche Strings als Auswahlelemente in der ChoiceBox darstellt.
Um Sicherzustellen, dass in manchen Textfelder nur Zahlen eingegeben werden können, so wird den entsprechenden Textfeldern ein "DecimalTextFormatter" zugewiesen.

Wenn nun auf den Button "Buchung erstellen" geklickt wird, so wird die Gültigkeit der eingegebenen und ausgewählten Daten geprüft. Unter anderem, dass das Check-Out Datum nach dem Check-In Datum liegt, oder dass die maximale Personenanzahl für den Raum nicht überschritten wird.

Sollte alles korrekt sein, so wird in einer Transaktion der Gast, seine Adresse, und die Verpflegungsbuchungen in der Datenbank transaktional persistiert.
Da der Gast seine Gästenummer im Prototypen nicht angeben kann, und somit nicht direkt mit Hilfe der ID überprüft werden kann, ob er schon in der Datenbank existiert, wird erst noch anderweitig gecheckt, ob dieser Gast bereits in der Datenbank angelegt ist.
Hierzu wird gesucht, ob es schon einen Gast mit dem angegebenen Vornamen, Nachnamen, Geburtsdatum und Email ODER Telefonnummer (falls sich eines geändert haben sollte) existiert. Falls ja, so werden die Telefonnummer oder Email des Gastes geupdated, sollten sie sich verändert haben. Ansonsten wird ein neuer Gast in der Datenbank angelegt. Das selbe Prinzip wird bei der Adresse angewendet.

Sollte bei einem der Datenbankzugriff ein Fehler auftreten, so wird dem Nutzer ein Nachrichtenfenster mit einer Fehlermeldung angezeigt. Sollte eine Eingabe des Nutzers nicht vorschriftsgemäß sein, so wird dieser mithilfe einer Warnmeldung darüber informiert und die Buchungsanlegung nicht gestartet.






### Datenmodell

Unten folgt das Datenbankschema des Buchungssystems in Form eines ERM in Krähenfußnotation.
Alle Dateien rund um die Datenbank und Datenarchitektur finden sie unter dem Branch [data-architecture](https://github.com/N4ims/hotel-system/tree/data-architecture)

Alle Tabellen die mit blauen Linien miteinander verknüpft sind, sind die Tabellen aus der aktuellen Version des Buchungssystem.
Die Tabellen, die rechts unten im Bild gruppiert sind, zeichnen Skizzen oder einfach nur undefinierte Tabellen auf, die für neue Funktionen in kommenden Versionen des Systems vorbehalten werden. Sie müssen zu einem späteren weiter ausgearbeitet werden und Änderungen können auftreten. Sie dienen als vorläufige, noch unausgereifte Skizzen.

![Datenschema](https://github.com/N4ims/hotel-system/blob/data-architecture/hotel_booking_datascheme.png "Datenschema für das Buchungssystem")

### Benutzerhandbuch
Siehe 
* [Prototyp](https://github.com/N4ims/hotel-system/wiki/Prototyp) für Setup und technische Information
* [Bedienungsanleitung] (https://github.com/N4ims/hotel-system/wiki/Bedienungsanleitung) für den Softwarenutzer

### Tests
JUnit5 Unittests sind vorhanden und können ausgeführt werden.
Dies kann z.B. durch Rechtsklick auf die den tests/java Ordner und auswählen des "Run 'All Tests'" Feldes gestartet werden.


