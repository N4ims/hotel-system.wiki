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

#### Klassendiagramm
![Klassendiagramm](https://github.com/N4ims/hotel-system/blob/models/class_diagram.svg?)

#### Programmablauf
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






### Datenarchitektur

Unten folgt das Datenbankschema des Buchungssystems in Form eines ERM in Krähenfußnotation.
Alle Dateien rund um die Datenbank und Datenarchitektur finden sie unter dem Branch [data-architecture](https://github.com/N4ims/hotel-system/tree/data-architecture?)

Alle Tabellen die mit blauen Linien miteinander verknüpft sind, sind die Tabellen aus der aktuellen Version des Buchungssystem.
Die Tabellen, die rechts unten im Bild gruppiert sind, zeichnen Skizzen oder einfach nur undefinierte Tabellen auf, die für neue Funktionen in kommenden Versionen des Systems vorbehalten werden. Sie müssen zu einem späteren weiter ausgearbeitet werden und Änderungen können auftreten. Sie dienen als vorläufige, noch unausgereifte Skizzen.

![Datenschema](https://github.com/N4ims/hotel-system/blob/data-architecture/hotel_booking_datascheme.png "Datenschema für das Buchungssystem")

Dieses Datenschema ist für eine Hotelbuchungssoftware konzipiert. Die Datenbank besteht aus mehreren Tabellen mit unterschiedlichen Attributen und Beziehungen zur Speicherung und Verwaltung verschiedener Aspekte von Hotelbuchungen, Gästeinformationen und anderen damit verbundenen Funktionen.

#### Tabellen

* `guests`: In dieser Tabelle werden Gästeinformationen wie persönliche Angaben und Kontaktinformationen gespeichert.

> * id (ganzzahlig, eindeutig, Primärschlüssel, auto-increment): Der eindeutige Bezeichner für einen Gast.
> * first_name (varchar(255)): Der Vorname des Gastes.
> * last_name (varchar(255)): Der Nachname des Gastes.
> * birthdate (Datum, optional): Das Geburtsdatum des Gastes.
> * address_id (ganze Zahl, optional): Der Fremdschlüssel, der auf die Adresstabelle verweist und die Adresse des Gastes darstellt.
> * telephone_number (varchar(255), optional): Die Telefonnummer des Gastes.
> * email_address (varchar(255), optional): Die E-Mail-Adresse des Gastes. Entweder Telefonnummer oder Email muss angegeben werden
> * member_since (Datum): Das Datum, an dem der Gast Mitglied wurde.


* `addresses`: In dieser Tabelle werden Adressen der Kunden gespeichert. 

> * id (int, primary key): Der eindeutige Bezeichner für eine Adresse.
> * street_name (varchar(255)): Der Straßenname der Adresse.
> * street_nr (varchar(255)): Die Hausnummer der Adresse.
> * postcode (varchar(255)): Die Postleitzahl der Adresse.
> * place (varchar(255)): Die Stadt/der Ort der Adresse.
> * country (varchar(255)): Das Land, in dem die Adresse liegt.


* `room_bookings`: In dieser Tabelle werden Details zur Zimmerbuchung eines Gastes erfasst.

> * id (int, primary key): Der eindeutige Bezeichner für eine Zimmerbuchung.
> * guest_id (int): Der Fremdschlüssel, der auf die Gästetabelle verweist und den Gast darstellt, der die Buchung vorgenommen hat.
> * room_id (int): Der Fremdschlüssel, der auf die Tabelle rooms verweist und den gebuchten Raum darstellt.
> * from_date (date): Das Anfangsdatum der Buchung.
> * to_date (date): Das Enddatum der Buchung.
> * number_of_adults (int): Die Anzahl der Erwachsenen, die in der Buchung enthalten sind.
> * number_of_children (int): Die Anzahl der Kinder (4-18 Jahre), die in der Buchung enthalten sind.
> * timestamp (timestamp, not null, default value "CURRENT_TIMESTAMP"): Der Zeitstempel, an dem die Buchung vorgenommen wurde.
> * notes (text, optional): Zusätzliche Notizen zur Buchung, wie z. B. diätetische Einschränkungen, Allergien oder Sonderwünsche.


* `room_occupations`: In dieser Tabelle werden Details zur Zimmerbelegung während des Aufenthalts eines Gastes erfasst. Eine Zimmerbelegung wird anhand der Zimmerbuchung erstellt und erfasst den tatsächlichen Zeitpunkt, an dem ein Gast das Zimmer belegt und verlässt.

> * id (int, primary key): Der eindeutige Bezeichner für eine Zimmerbelegung.
> * room_booking_id (int): Der Fremdschlüssel, der auf die Tabelle room_bookings verweist und die mit der Belegung verbundene Buchung darstellt.
> * room_id (int): Der Fremdschlüssel, der auf die Tabelle rooms verweist und den belegten Raum darstellt.
> * check_in (timestamp): Der Zeitpunkt, an dem der Gast eingecheckt hat.
> * check_out (timestamp): Der Zeitpunkt, an dem der Gast ausgecheckt hat.
> * deposit (int): Der vom Gast gezahlte Kautionsbetrag in Cent.
> * room_left_behind_acceptable (boolean): Gibt an, ob das Zimmer vom Gast in einem akzeptablen Zustand hinterlassen wurde.
> * notes (text, optional): Zusätzliche Notizen zur Zimmerbelegung.

* `room_types`: Diese Tabelle beschreibt die verschiedenen Zimmertypen, die im Hotel verfügbar sind.

> * id (ganze Zahl, Primärschlüssel): Der eindeutige Bezeichner für einen Zimmertyp.
> * type (varchar(255)): Der Name des Zimmertyps (z. B. Einzelzimmer, Doppelzimmer, Suite).
> * description (text): Eine Beschreibung des Zimmertyps.
> * number_of_beds (int): Die Anzahl der Betten im Zimmertyp.
> * max_persons (int): Die maximale Anzahl von Gästen, die im Zimmertyp zugelassen sind.
> * base_price (int): Der Grundpreis für den Zimmertyp in Cent
> * size (int): Die Größe des Zimmertyps in Quadratmetern.


* `ammenities`: Diese Tabelle enthält Informationen über die verschiedene Annehmlichkeiten/Zimmereigenschaften von Zimmertypen wie zum Beispiel Vorhandensein einer Fußbodenheizung, Minibar oder Klimaanlage

> * id (int, primary key): Der eindeutige Bezeichner für eine Annehmlichkeit/Zimmereigenschaft.
> * name (varchar(255)): Der Name der Annehmlichkeit.
> * description (text, optional): Eine Beschreibung der Annehmlichkeit.


* `room_type_amenities`: Diese Tabelle stellt eine Many-to-many-Beziehung zwischen room_types und amenities her.

> * id (int, primary key): Der eindeutige Bezeichner für die Annehmlichkeit eines Zimmertyps.
> * room_type_id (int): Der Fremdschlüssel, der auf die Tabelle room_types verweist und den mit der Annehmlichkeit verbundenen Zimmertyp darstellt.
> * amenity_id (int): Der Fremdschlüssel, der auf die Tabelle amenities verweist und die dem Zimmertyp zugeordnete Annehmlichkeit darstellt.


* `catering_types`: In dieser Tabelle werden Informationen über die verschiedenen vom Hotel angebotenen Verpflegungsoptionen gespeichert.

> * id (int, primary key): Der eindeutige Bezeichner für einen Verpflegungstyp.
> * type (varchar(255)): Der Name des Verpflegungstyps.
> * description (varchar(255)): Eine Beschreibung des Verpflegungstyps.
> * price (int): Der Preis für die Verpflegungsart pro Tag und Person in Cent


* `catering_bookings`: In dieser Tabelle werden Buchungen für Verpflegungsdienstleistungen erfasst.

> * id (int, primary key): Der eindeutige Bezeichner für eine Verpflegungsbuchung.
> * catering_type_id (int): Der Fremdschlüssel, der auf die Tabelle catering_types verweist und die mit der Buchung verbundene Verpflegungsart angibt.
> * room_booking_id (int): Der Fremdschlüssel, der auf die Tabelle room_bookings verweist und die mit der Verpflegungsbuchung verknüpfte Raumbuchung angibt.
> * from_date (date): Das Startdatum für die Verpflegungsleistung.
> * to_date (date): Das Enddatum für die Verpflegungsdienstleistung.


* `package_types`: Diese Tabelle beschreibt die verschiedenen vom Hotel angebotenen Pakete.

> * id (int, primary key): Der eindeutige Bezeichner für einen Pakettyp.
> * type (varchar(255)): Der Name des Pakettyps.
> * description (text): Eine Beschreibung des Pakettyps.
> * price (int): Der Preis für die Paketart.
> * amount (int): Die Anzahl der in der Paketart enthaltenen Artikel oder Dienstleistungen.


> 'package_bookings': Diese Tabelle beschreibt die verschiedenen Paketbuchungen die ein Nutzer für seinen Aufenthalt dazubuchen kann. Z.B ein Wellnesspaket oder ein Weinpaket.

> * id (integer, primary key): Der eindeutige Bezeichner für einen Paketbuchnug.
> * package_type_id (integer): Der Fremdschlüssel, der auf die Tabelle package_types verweist und die mit der Buchung verbundene Paketart darstellt.
> * room_booking_id (integer): Der Fremdschlüssel, der auf die Tabelle room_bookings verweist und die mit der Paketbuchung verbundene Raumbuchung darstellt.
> * for_date (date, optional): Das konkrete Datum, für das das Paket gebucht wird. Hier muss kein Datum angegeben werden, weil nicht alle
> * timestamp (timestamp): Der Zeitpunkt an dem das Paket gebucht wurde.


* `room_cleanings`: Diese Tabelle speichert Informationen über Zimmerreinigungsereignisse.

> * id (integer, primary key): Die eindeutige Kennung für eine Zimmerreinigung.
> * room_id (integer): Der Fremdschlüssel, der auf die Tabelle "rooms" verweist und das gereinigte Zimmer repräsentiert.
> * cleaning_personnel_id (integer): Der Fremdschlüssel, der auf die Tabelle "users" verweist und das Reinigungspersonal repräsentiert.
> * date (date): Das Datum der Zimmerreinigung.
> * start_time (timestamp): Die Startzeit der Zimmerreinigung.
> * end_time (timestamp, optional): Die Endzeit der Zimmerreinigung, leer, wenn die Reinigung noch aktiv ist.
> * cleaning_type_id (integer): Der Fremdschlüssel, der auf die Tabelle "cleaning_type" verweist und dir Reinigungsart repräsentiert.


* `cleaning_types`: Diese Tabelle speichert Informationen über die verschiedenen Reinigungsarten von Zimmern.
> * id (integer, primary key): Die eindeutige Kennung für eine Reinigungsart.
> * type (varchar(255)): Der Name des Reinigungstypen.
> * description (text): Eine Beschreibung des Reinigungstypen.


* `users`: Diese Tabelle speichert Informationen über Benutzer der Hotelbuchungssoftware, wie Mitarbeiter oder Reinigungspersonal.

> * id (integer, primary key): Die eindeutige Kennung für einen Benutzer.
> * first_name (varchar(255)): Der Vorname des Benutzers.
> * last_name (varchar(255)): Der Nachname des Benutzers.
> * email (varchar(255), optional): Die E-Mail-Adresse des Benutzers, nur erforderlich für die Möglichkeit, das Passwort per E-Mail zurückzusetzen.
> * telephone_number (varchar(255), optional): Die Telefonnummer des Benutzers.
> * password (varchar(255)): Das gehashte Passwort des Benutzers.
> * security_question_answer (varchar(255)): Die gehashte Antwort auf die Sicherheitsfrage des Benutzers.
> * user_role_id (integer): Der Fremdschlüssel, der auf die Tabelle "user_roles" verweist und die Rolle des Benutzers repräsentiert.
> * isActive (boolean): Wenn 'true' ist der Benutzeraccount aktiv und man kann sich mit diesem Account anmelden und die Software bedienen. Bei 'false' kann sich mit dem Account nicht mehr angemeldet werden und die Rechte sind ausgesetzt. Dies dient zu Dokumentationszwecken. Falls ein Mitarbeiter da Unternehmen verlässt, möchte ihn trotzdem weiterhin speichern. Z.B. wenn eine Putzkraft aufhört, beim Hotel zu arbeiten, soll zu Dokumentationszwecken trotzdem noch nachvollzogen werden können, wann sie welche Zimmer geputzt hat.


* `user_roles`: Diese Tabelle speichert Informationen über verschiedene Benutzerrollen in der Hotelbuchungssoftware.

> * id (integer, primary key): Die eindeutige Kennung für eine Benutzerrolle.
> * role (varchar(255)): Der Name der Benutzerrolle.
> * description (text, optional): Eine Beschreibung der Benutzerrolle.


* `courses`: Diese Tabelle speichert Informationen über Kurse oder Aktivitäten, die vom Hotel angeboten werden.

> * id (integer, primary key): Die eindeutige Kennung für einen Kurs.
> * name (varchar(255)): Der Name des Kurses.
> * description (text): Eine Beschreibung des Kurses.
> * price (varchar(255)): Der Preis für den Kurs.
> * tutor_id (int): Der Fremdschlüssel, der auf die Tabelle "tutors" verweist und den Kursleiter repräsentiert.

Weitere Tabellen auf der bildlichen Ansicht des Datenschemas sind Skizzen für Tabellen, die mit zukünftigen Funktionen des Hotelsystems gebraucht werden.
Sie werden in dieser Dokumentaion nicht genauer erklärt, da sie für die aktuelle Version des Systems nicht benötigt werden und auch nicht in der produktiven Datenbank angelegt werden.


### Benutzerhandbuch
Siehe 
* [Prototyp](https://github.com/N4ims/hotel-system/wiki/Prototyp) für Setup und technische Information
* [Bedienungsanleitung] (https://github.com/N4ims/hotel-system/wiki/Bedienungsanleitung) für den Softwarenutzer

### Tests
JUnit5 Unittests sind vorhanden und können ausgeführt werden.
Dies kann z.B. durch Rechtsklick auf die den tests/java Ordner und auswählen des "Run 'All Tests'" Feldes gestartet werden.


