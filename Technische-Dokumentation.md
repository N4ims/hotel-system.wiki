## Architektur

### Klassendiagramm

### 

### Datenschema
Unten folgt das Datenbankschema des Buchungssystems in Form eines ERM in Krähenfußnotation.
Alle Dateien rund um die Datenbank und Datenarchitektur finden sie unter dem Branch [data-architecture](https://github.com/N4ims/hotel-system/tree/data-architecture)

Alle Tabellen die mit blauen Linien miteinander verknüpft sind, sind die Tabellen aus der aktuellen Version des Buchungssystem.
Die Tabellen, die rechts unten im Bild gruppiert sind, zeichnen Skizzen oder einfach nur undefinierte Tabellen auf, die für neue Funktionen in kommenden Versionen des Systems vorbehalten werden. Sie müssen zu einem späteren weiter ausgearbeitet werden und Änderungen können auftreten. Sie dienen nur als vorläufige, nicht vollends ausgereifte Skizzen.
![Datenschema](https://github.com/N4ims/hotel-system/blob/data-architecture/hotel_booking_datascheme.png "Datenschema für das Buchungssystem")

### Architektur
Der Prototyp ist eine JavaFx Anwendung und folgt der Model-View-Controller Architektur. Diese ist in etwas abgewandelter Form implementiert: Es gibt Views, die durch .FXML Dateien beschrieben werden, Controller die die Logik der Views bereitstellen. JPA Entitätsklassen bilden die Datenbankentabellen in Java ab und werden 
