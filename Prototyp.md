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
# Scope
# Mocking