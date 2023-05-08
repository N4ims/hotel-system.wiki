# Installationsanleitung


## Datenbank einrichten

### DBMS und Datenbankserver installieren
1. Bitte downloaden und installieren sie das Datenbankmanagementsystem MariaDB und Benutzeroberfläche HeidiSQL.
2. Nutzen Sie dazu folgenden [Link](https://mariadb.org/download/?t=mariadb&p=mariadb&r=10.11.2&os=windows&cpu=x86_64&pkg=msi&m=hs-esslingen). Bitte wählen Sie die Version MariaDB Server 10.12.2 und das MSI Package aus und downloaden Sie die Datei.
3. Starten Sie die Installation indem Sie auf die gedownloadete Datei klicken.
4. Klicken Sie weiter und stimmen Sie den Lizenzvereinbarungen zu.
5. Klicken Sie bei Sicht 'benutzerdefinierte Einstellung' auf das Festplattenicon neben "HeidiSQL" und wählen sie "Komplette Funktion auf Festplatte speichern". Klicken Sie nun weiter.
6. Wählen Sie ein Passwort für den Datenbankserver aus und setzen Sie einen Haken bei: "UTF8 als Standard Zeichensatz verwenden".
7. Überprüfen Sie, dass der TCP Port auf 3306 gesetzt ist und drücken Sie weiter.
8. Klicken Sie auf "Installieren".
9. Klicken Sie auf "Beenden".
10. Der Datenbankserver sollte nun auf ihrem Gerät installiert sein.

> Sie können sich nun mit dem Programm "HeidiSQL" mit dem Datenbankserver verbinden und diesen verwalten.


### Datenbank einrichten
Downloaden Sie folgende Datei: [setup_tables.sql](https://github.com/N4ims/hotel-system/blob/data-architecture/setup_tables.sql).
1. Öffnen Sie HeidiSQL, sie sollten dies mithilfe der Windows Suchleiste nach Installation des Datenbankservers finden können.
2. Geben Sie das Passwort ein und loggen sich auf dem Datenbankserver ein.
3. Drücken Sie mit Rechtsklick auf die Seerobbe ;), die Datenbankserver Verbindung (diese können Sie gerne in z.B. "Techlodge" umbenennen) und klicken "Erstellen..."->"Datenbank".
4. Nennen Sie die Datenbank 'hotel_system' und klicken sie auf erstellen.
5. Drücken Sie mit einem Klick links auf die neu erstellte Datenbank "hotel-system".
6. Wählen Sie nun in der oberen Navigationsleiste "Datei"->"Run SQL file..." aus und wählen sie die eben installierte Datei `setup_tables.sql` aus.

Nun sollte der SQL Code ausgeführt werden und die Datenbank aufgesetzt und die benötigten Tabellen mit Beispieldaten befüllt werden.



## Prototyp einrichten
### Repository laden
1. Öffnen Sie sich die IDE (Integrated Development Environment).
2. Dazu empfehlen wir [IntelliJ](https://www.jetbrains.com/idea/download/download-thanks.html?platform=windows&code=IIC).
3. Öffnen Sie IntelliJ und drücken auf 'Projekt erstellen mit VCS'.
4. Wählen Sie als Versionskontrollsystem 'Git' aus und geben Sie diesen Link als Quelle an:.
`https://github.com/N4ims/hotel-system.git`.
5. Falls Ihnen angezeigt wird: 'SDK auswählen', so klicken Sie diesen Button und wählen die SDK Java17 SapMachine aus.
6. Navigieren Sie nun im Projektordner zu "src/main/resources"->"META-INF"->"persistence.xml" und öffnen sie diese Datei.
7. Ersetzen Sie nun den user durch Ihren Datenbankuser (im Normalfall "root"), das Passwort durch ihr vergebenes Datenbankserver Passwort und ändern Sie die Adresse zu der von Ihnen vergebenen Adresse des Datenbankservers + "/name_der_datenbank" (Wenn Sie die Anleitung bisher genau befolgt haben: "jdbc:mariadb://localhost:3306/hotel_system").

### Maven javafx:run Plugin ausführen
1. Falls Ihnen IntelliJ nun vorschlägt, ein Maven Projekt aus dem Repository aufzusetzen, so stimmen sie dem zu.
2. Öffnen Sie nach Laden des Repositories in IntelliJ die pom.xml und falls ihnen im Quelltextfenster ein "m" mit einem "Laden" Symbol angezeigt wird, so klicken Sie darauf. Dadurch Laden Sie die benötigten Dependencies ins Projekt.
3. Klicken Sie nun auf der Navigationsleiste an der rechten Seite auf "Maven" und dann auf "Alle maven Projekte laden"
4. Öffnen Sie nun die darunter liegende Ordnerstruktur "hotelsystem"->"Plugins"->"javafx" und lösen Sie mit einem Doppelklick "javafx:run" aus. Die Applikation sollte nun starten


***


## Beschreibung
Dieser Prototyp gibt den Benutzern des Systems die Möglichkeit eine neue Buchung anzulegen. Die Benutzer können in diesem Fall Admins sowie Rezeptionisten sein. Dies lässt daran erkennen, dass an der linken Navigationsleiste der Punkt "Mitarbeiter" fehlt, siehe Bedienungsanleitung. 


***

# Scope & Mocking
Im Prototypen wird der Prozess des Buchung anlegens ermöglicht. 
Nicht alle Funktionen des späteren Produktes wurden hier implementiert, besonders die Anfangssicht mit dem Übersichtskalender wurde gemockt, nur der Button "Buchung anlegen" löst eine Aktion aus. Die anderen Auswahlelemente sind nicht gefüllt, der Übersichtskalender ein statisches Bild und mit der Navigationsleiste kann man nur von der Sicht "Buchung anlegen" mit Klicken auf "Übersicht" zurück navigieren. Mit einem Hinzufügen eines Navigationsbefehls kann man aber leicht weitere Navigationen hinzuschalten. 

Im Prototypen wurde die UI leicht verändert, besonders in der tatsächlichen 'Buchung anlegen' Sicht. Dort sind die Eingabefelder im Vergleich zum UI Mockup unterschiedlich positioniert, auch die Paketauswahl wurde zwecks zuätzlichem Implementierungsaufwand weggelassen. Hier wurden die Felder mit Informationen zur Bezahlung weggelassen, weil diese Schnittstelle zum Bezahlungssystem erst in einer späteren Version verfügbar sein soll. Somit fehlt eine Komponente des Views und die anderen Komponenten wurden umgeordnet, um die Übersichtlichkeit weiterhin zu bewahren. Auch ist der Kalender zum Auswählen eines Zeitraumes ein undynamisches Bild anstatt eines verwendbaren Elementes. Auch wurde auf den Login und die Benutzermechanik verzichtet und der Prototyp stellt die App aus der Sicht eines angemeldeten Benutzer mit den Rechten eines Rezeptionisten dar, ohne jedoch den Benutzer wechseln zu können.

Diese Sicht ist funktionsfähig, ihre Auswahlelemente werden mit tatsächlichen Datenbankabfragen dynamisch befüllt, Eingaben werden überprüft und Zimmerbuchungen und Gäste können tatsächlich in der Datenbank angelegt werden.

Fehlermeldungen für Unverfügbarkeit der Datenbank und falsche Nutzereingaben werden mithilfe eines erscheinden Hinweisfeldes angezeigt.

***


# Ablauf und Bedienung
Auf der ersten Seite dieses Mockups wird dem Benutzer eine Übersicht über alle freien Zimmer zum ausgewählten Zeitpunkt angezeigt. In der oberen Leiste lässt es sich nach verschiedenen Daten filtern. So hat der Benutzer die Möglichkeit in dem ersten Auswahlfeld die Zimmerart auszuwählen, für welche er eine Buchung vornehmen möchte. Nebenan wählt er ein Check-in sowie ein Check-out Datum aus, sprich den Zeitraum zu welchem der Gast in dem Hotel übernachten möchte. Rechts davon kann der Benutzer nach freien beziehungsweise belegten Zimmern filtern. Die ausgewählten Daten werden in dem sich untendrunter befindlichen graphischen Übersichtkalender zusammengefasst. Beispielhaft wurde hier der Zeitraum vom 18.04.2023 bis zum 20.04.2023 ausgewählt, in welchem alle freien Zimmer angezeigt werden. Dies lässt sich an den dunkelblau markierten Daten erkennen.
Diese Auswahlfelder sind nur beispielhaft dargestellt und haben im Prototypen keine Funktion. Genauso ist der Übersichtskalender gemockt und nur ein Bild, da dieser nicht relevant für den Use-Case 'Buchung anlegen' ist und der Aufwand für dessen Implementierung den Nutzen zur Darstellung des Use-Cases bei weitem übersteigt.
<br>

Möchte der Benutzer eine neue Buchung hinzufügen, so muss er auf den Button "Buchung anlegen" in der rechten oberen Ecke drücken.
Dies bringt ihn auf die Seite, auf welcher er die Möglichkeit hat eine neue Buchung anzulegen.<br>
In der oberen Leiste kann der Benutzer die Sprache von deutsch auf englisch wechseln, indem er auf den dafür passenden Button drückt. Anschließend wird der Screen neu geladen und dem Nutzer in der ausgewählten Sprache angezeigt.<br>

Der Benutzer kann nun ein Check-in sowie Check-out Datum festlegen, indem er auf das Kalendersymbol neben dem Feld drückt. So erscheint ein Kalender, in welchem der Benutzer ein Datum für die An- und Abreise bestimmen kann. Bei dem Dropdownmenu nebenan kann der Rezeptionist den gewünschten Raumtyp des Kunden auswählen.
Wenn Check-In und Check-Out Datum angelegt sind, sowie ein Zimmertyp ausgewählt ist, werden im Raumnummer Dropdownmenu die für diesen Zeitraum freien Zimmer angezeigt. Die passende Raumnummer und die Art der Verpflegung lässt sich dann durch Dropdownmenüs auswählen. Die Anzahl der Erwachsenen und Kinder legt man durch die Eingabe einer Zahl in das dafür vorgesehene Feld fest. In das Feld Notizen kann der Rezeptionist das gewünschte Weinpaket des Kunden sowie besondere Wünsche des Gastes und andere Notizen eintragen. Das eingetragene Weinpaket kann dann über die Schnittstelle zu dem Weingut Merlot bestellt werden. Genauere Informationen hierzu sind unter dem Reiter Bedienungsanleitung zu finden. Über die Abbildung des Kalenders lässt sich zur Zeit noch nicht alternativ das Anreise sowie Abreisedatum festlegen, denn dieser ist nur ein Screenshot und im Prototypen nicht implementiert. Dessen Implementierung erfolgt in den ersten Release Versionen.
<br>

Auf der rechten Hälfte dieser Seite kann der Benutzer die Kontaktdaten des Kunden anlegen. Dies macht er durch die jeweils passende Eingabe der Daten in das entsprechende Feld. Sind alle Daten vollständig, so muss der Benutzer auf den Button "Buchung anlegen" in der rechten unteren Ecke drücken. Das System prüft dabei im Hintergrund, ob alle Daten für ein erfolgreiches Anlegen der Buchung vorhanden und korrekt sind. Wenn Daten unvollständig oder unkorrekt sind, wird eine Warnmeldung ausgegeben und der Benutzer kann keine Buchung anlegen. Dies passiert z.B. wenn das Check-Out Datum vor auf dem Check-In Datum liegen, zu viele Gäste für den Raum angegeben werden, Check-In oder Check-Out Datum fehlen.
<br>

Sind alle Daten korrekt angegeben, wird die Zimmerbuchung, Verpflegungsbuchungen und (falls der Gast noch keine vorherige Buchung hatte) ein neuer Gast samt Adresse in der Datenbank angelegt. Sollte hierbei ein Fehler auftreten und die Datenbank nicht erreichbar sein, wird dies mithilfe einer Fehlermeldung angezeigt und die Buchung dementsprechend nicht angelegt. Dieser Datenbankfehler kann auch beim Laden der 'Buchung anlegen' Seite auftreten und beim Ändern der Check-In und Check-Out Daten, bei dem die freien Räume neu aus der Datenbank geladen werden.
Der Nutzer wird dazu aufgefordert, seine Aktion neu auszuführen und bei wiederholtem Auftreten des Fehlers den Support zu kontaktieren.
