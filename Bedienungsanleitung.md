Hier wird das Programm erklärt mit vielen nutzerfreundlichen Screenshots :)
## Vorwort

Diese Software ermöglicht Hotelangestellten wie Rezeptionisten und Adminkräften eine übersichtliche Verwaltung von ihren Hotelzimmern, Buchungen und Reinigungsstaus. 
Dies bedeutet, dass genannte Mitarbeiter*innen des Hotels nun leicht Eigenschaften von Räumen ändern, oder neue Räume in ihrem System hinzufügen können. Weiter ermöglicht die Software das Hinzufügen, Verändern und Löschen von Buchungen. Eine Gesamtübersicht aller Räume in Kalenderdarstellung hilft den Benutzern des Systems einen Überblick über gebuchte und freie Zimmer zu bekommen und somit schnell neue Buchungen vornehmen zu können.<br> 
Ob eine Tages- oder Endreinigung für ein Zimmer anfällt beziehungsweise, ob dieses schon gereinigt wurden, lässt sich ebenfalls über die neue Software anzeigen. Das Reinigungspersonal erhält Zugriff auf den Reinigungsstatus, so dass es immer die entsprechende Reinigung vornehmen kann. Dem Admin des Systems wird die Möglichkeit erteilt sein Reinigungspersonal zu verwalten, sprich neue Kräfte hinzuzufügen, welche zu entfernen sowie sie zu bearbeiten, im Falle, dass sich beispielsweise etwas an den Mitarbeiterdaten geändert hat.<br>
Der Fokus der entwickelten Software liegt auf dem Suchen nach freien Zimmern in einem selbst ausgewählten Zeitraum und das anschließende Hinzufügen einer Buchung. Hiermit sollen neu eingehende Anfragen von Kunden für freie Zimmer schneller bearbeitet werden können.

***

## Hintergrund

Eingesetzt wird die Software in dem Hotel "Auf dem Weinberg", das von Dr. Carla von Bettwitz betrieben wird. "Auf dem Weinberg" befindet sich in Völkerswalden, ein 2000-Einwohner-Großdorf an der südlichen Weinstraße, welches nun nach der Digitalisierung unteranderem die Benutzung Glasfaser zur Verfügung steht. Örtliche Berufe, wie das Reisebüro von Mia Reis, der Friseur betrieben von Bruno Bärber, die Eisdiele von Familie Gelatelli, das Weingut von Michelle und Max Merlot sowie das Hotel von Dr. Carla von Bettwitz, werden hier jeweils durch ein Softwareteam unterstützt. <br>
"Auf dem Weinberg" ist ein familienfreundliches Hotel, welches über 50 Zimmer und einen Frühstückssaal verfügt. Neben Einzelzimmern und Doppelzimmern sowohl mit einem als auch mit zwei Betten, werden Business-, Deluxe- und Familienzimmer angeboten.

***

## Entwicklerteam

Entwickelt wurde die Software von Nikos Orth, Katharina Schlembach, Angelina Schwarzkopf und Lennart Schönen.

***

## Use Cases

### Use Case Diagramm:
![Use Case Diagramm](https://github.com/N4ims/hotel-system/blob/models/use_case_diagram.drawio.svg?)

**Admin kann...**

... neues Putzpersonal hinzufügen

... bestehende Daten zum Putzpersonal ändern

... bestehendes Personal aus dem System entfernen

**Rezeptionist und Admin können...**

... Buchungen ändern

... Buchungen löschen

... eine neue Buchung hinzufügen
* wenn eine Email Adresse gegeben ist, dann wird automatisch dem Gast eine Mail mit der Buchungsbestätigung geschickt. Diese beinhaltet neben den Buchungsdetails, die ausgewählte Zahlungsmethode mit IBAN beziehungsweise einen QR Code, wenn die Paypal Zahlungsmethode ausgewählt wurde 

... den Reinigungsstatus von allen Zimmern ändern

... den Reinigungsstatus von allen Zimmern überprüfen

... den Status von Zimmern überprüfen
* ob sie belegt sind
* ob sie frei sind

... nach freien Zimmern zu bestimmten Zeiträumen suchen

... neue Räume erstellen

... Raumeigenschaften ändern

... Räume aus dem System entfernen

**Reinigungspersonal kann...**

... überprüfen welche Räume noch gereinigt werden müssen
* wenn es das Endreisedatum ist, dann kommt es zu einer Endreinigung
* wenn es nicht dem Endreisedatum entspricht, dann wird eine Tagesreinigung gemacht

... bestätigen, dass sie ein Zimmer gereinigt haben

***

## Use Case Dokument

**Name und ID:** Rezeptionist sucht auf Anfrage eines Kunden ein freies Zimmer in einem bestimmten Zeitraum, ID1<br>
**Status:** in Arbeit<br>
**Version:** 1.0; Nikos Orth, Katharina Schlembach, Angelina Schwarzkopf, Lennart Schönen<br>
**Description:** Rezeptionist kann im System nach Zimmern suchen, die für einen vorher angegebenen Zeitraum frei sind<br>
**Actors:** Rezeptionist, Admin<br>

**Basic Flow:**	
1. Benutzer ruft das System auf
2. Benutzer drück auf der linken Navigationsbar auf den Button Übersichtskalender
3. Übersichtskalender erscheint. Er zeigt eine Übersicht über alle Zimmer und deren voreingestellten Buchungsstatus an
4. Benutzer wählt über Filterfunktion aus, nach welchen Zimmerkriterien er suchen möchte: insbesondere Zeitraum, Anzahl Personen
5. Benutzer klickt Checkbox an, dass nur im ausgewählten Zeitraum freie Zimmer angezeigt werden sollen
6. Kalender, der vorher noch Buchungen für alle Zimmer angezeigt hat, zeigt den Zeitraum, der definiert wurde, markiert diesen farblich, und zeigt nur noch Zimmer an, die der Auswahl entsprechen
7. Nutzer kann dem Kunden freie Zimmer präsentieren
8. Use Case endet erfolgreich

**Trigger:** Rezeptionist erhält die Anfrage eines Kunden, ob es zu einem bestimmten Zeitraum noch ein freies Zimmer gibt

**Alternate Flow:**<br>
1. Nutzer kann nach Schritt 6 über Auswahlleiste nach Zimmertyp filtern, weiter bei Schritt 7<br>
2. Nutzer kann nach Rücksprache mit Kunden Zimmerdaten (Zeitraum, Anzahl der Personen) ändern, weiter bei Schritt 6

**Precondition:**<br>
Benutzer ist angemeldet<br>
Der angemeldete Benutzer hat für den Use Case alle nötigen Rechte<br>
Datenverbindung ist stabil<br>

**Postcondition:**	Unbelegte Zimmer gefunden

**Related Use Cases:**	<br>
Nutzer kann sich Intervalle anzeigen lassen, zu denen Zimmer frei sind<br>
Zimmer in einem bestimmten Zeitraum auswählen/ anzeigen lassen



***

## Schnittstelle
Unsere Hotelsoftware verfügt über eine Schnittstelle zu dem Weingut von Herr und Frau Merlot. Dies bedeutet, dass wir bei entsprechendem Wunsch der Gäste Ihnen ein Weinpaket zur Verfügung stellen. <br>
Im Detail funktioniert dies folgendermaßen:
Sobald man eine neue Buchung anlegen möchte, wird man neben der Eingabe der Kontaktdaten des Kunden dazu aufgefordert in ein Notizfeld einzutragen, ob und welches Weinpaket der Kunde gerne haben möchte. Das Hotel stellt hierbei verschiedene Weinpakete zur Verfügung zwischen denen der Kunde sich entscheiden kann. Sobald die Buchung abgeschlossen ist, wird automatisch an das Weingut eine Mail versendet, wenn sich in dem Notizfeld eine Eingabe befindet. Wird das Feld leer gelassen, bekommt das Weingut keine automatische Mail. Die Mail enthält den Wein, welchen sich der Kunde ausgesucht hat sowie den Zeitpunkt zu welchem der Wein benötigt wird, sprich dem Anreisedatum des Kunden. Sobald die Mail bei dem Weingut eingegangen ist, versenden sie eine Bestätigungsmail an das Hotel, dass sie die Bestellung erhalten haben. Anschließend bereiten sie die entsprechende Bestellung vor, sodass ungefähr zwei Tage vor dem Anreisetag der Gäste ein Mitarbeiter des Hotels den Wein beim Weingut abholen kann. Das genaue Abholdatum kommuniziert das Weingut per Mail. Auf Grund, dass sich das Hotel und das Weingut in einem 2000 Einwohnerdorf befinden, stellt dies kein Problem dar zum "Nachbarbetrieb" zu fahren. Sollte der Anreisetag der Gäste bereits der sein, an welchem die Buchung eingeht, so wird die Mail automatisch geflaggt mit hoher Priorität versendet. Dies lässt sich an dem roten Ausrufezeichen erkennen, mit welchem sich Mails versenden lassen. Für das Weingut bedeutet das, dass es noch an dem heutigen Tag der Wein fertig gemacht und von einem Mitarbeiter des Hotels abgeholt werden muss. Dies gilt auch für Reservierungen ab dem darauffolgenden Tag. Ist dies für das Hotel nicht möglich, werden sie trotzdem so schnell wie möglich den Wein fertig machen und der Kunde würde in diesem Fall den Wein im Laufe seines Aufenthaltes bekommen.<br>


***
## Figma
Dieses Tool wurde verwendet, um die UI Mockups sowohl für den Kunden als auch das Hotel zu erstellen. Möchte man auf das Figma zugreifen, kann man dies über folgende Links tun.<br>
[Figma UI Mockup für den Kunden](https://www.figma.com/file/hhO61RNBmAl3NCIWRuU5Ln/UI-für-den-Kunden?type=design&node-id=0-1&t=bfAbAQrmI9RoydTA-0) Über diesen Link gelangt man auf das UI Mockup für den Kunden<br>
[Figma UI Mockup für das Hotel](https://www.figma.com/file/BJrwWyqqZSeGQ480g8mPsx/UI-für-das-Hotel?type=design&node-id=0-1&t=YhvmmbQB1MKSeV7y-0) Über diesen Link gelangt man auf das UI Mockup für die Hotelsoftware<br>
Hat man diese Links geöffnet, werden alle einzelne Screens angezeigt. Möchte man sich die Screens zusammenhängend anschauen, kann man auf den Pfeil, rot eingekreist, drücken. In diesem Fall kann man sich durch die einzelnen Screens durchdrücken und selber durchnavigieren. Dies entspricht dann den Funktionen, über die die Software auch verfügen soll.

<img width="1439" alt="image" src="https://user-images.githubusercontent.com/128059135/236671646-3a86a9d9-d9ed-4464-9a0d-9b1fb28e7ab5.png">

<br>
Auf dem UI Mockup für das Hotel gibt es zwei Flows, welche man bedienen kann. Um zwischen diesen zu wechseln, drückt man auf den jeweils anderen Flow. Der eine Flow beschreibt die Hotelsoftware, der andere Flow die App für die Reinigungskräfte.
<img width="1434" alt="image" src="https://user-images.githubusercontent.com/128059135/236672087-136fed37-7002-4927-915e-c8f1ef434f62.png">

<br>
Entspricht die Größendarstellung der Seiten nicht der des Browserfensters, so empfiehlt es sich auf folgenden Button zu drücken:
<img width="1437" alt="image" src="https://user-images.githubusercontent.com/128059135/236672391-3e9924b3-c728-4bda-ae6d-d15de18bf026.png">


<br>
Möchte man sich selber durch die einzelnen Funktionen des UI Mockups klicken, so kann man durch ein Klick irgendwo in die Oberfläche sehen, hinter welchen Buttons beziehungsweise Wörtern eine Verlinkung auf eine andere Seite zu finden ist. Dies lässt sich an der blauen Hervorhebung dieser Wörter erkennen. Andernfalls hat man die Möglichkeit sich an der im Anschluss hieran folgenden Erläuterung der einzelnen Screens durch die Seiten zu klicken.



## UI für den Kunden
Im folgenden wird die Benutzeroberfläche der Website für den Kunden beschrieben, wenn er bei dem Hotel "Auf dem Weinberg" ein Zimmer buchen möchte. Diese Website wird erst in späteren Versionen zur Verfügung stehen. Zurzeit ist es nur möglich Buchungen per Telefon oder vor Ort vorzunehmen. Die folgenden Unterüberschriften beschreiben die einzelnen Seiten, wie sie in Figma, die Software, die zum Erstellen von Prototypen UI Design verwendet wurde, betitelt wurden. [Figma UI Mockup für den Kunden](https://www.figma.com/file/hhO61RNBmAl3NCIWRuU5Ln/UI-für-den-Kunden?type=design&node-id=0-1&t=bfAbAQrmI9RoydTA-0)

### **Homepage**<br>
Auf der Startseite der Internetseite des Hotels "Auf dem Weinberg" gibt es in der oberen rechten Ecke eine Navigationsleiste mit den Reitern "Home", "Zimmer", "Kontakt" und "Über uns". Wenn man auf eines dieser Wörter drückt, gelangt man auf die jeweiligen Seiten.<br>
In der Mitte der Seite befindet sich ein Schriftzug, der über keine weiteren Funktionen verfügt. Links oben in der Ecke befinden sich die deutsch und amerikanische Flagge. Drückt man auf die deutsche Flagge erscheint die selbe Seite in deutsch und drückt man auf die amerikanische Flagge, dann erscheint die Seite in englischer Sprache. Standardmäßig wird die Seite in deutsch geladen. Dieser Prozess ist nicht Bestandteil des UI-Mockups. Unten auf der Startpage befindet sich ein Button "hier buchen" und ein Pfeil der nach unten zeigt. Sobald man auf diesen Pfeil drückt, wird man auf der Startpage nach unten navigiert zu der Seite "Scroll von Home". Wenn man auf den Button "hier buchen" drückt, gelangt man auf die Seite "Scroll von Räume 1".<br>
<img width="397" alt="image" src="https://user-images.githubusercontent.com/128059135/236660580-be13f354-a003-4867-a6bf-207df07f7d73.png">


### **Scroll von Home**<br>
Auf dieser Seite sind Kundenbewertungen zu dem Hotel gelistet. Die Interaktionen, die ein Besucher der Website vornehmen kann ist, dass er auf alle Pfeile drücken kann. Über den Pfeil oben links in der Ecke gelangt man zurück auf die Seite "Homepage". Drückt er auf einen der beiden unteren Pfeile, wird jeweils immer eine andere Kundenbewertung angezeigt. In diesem Zusammenhang ändert sich auch immer das Bild, welches oben drüber platziert ist. Drückt der Benutzer auf den linken Pfeil, wird automatisch zu dem Bild auf der linken Seite gewechselt. Drückt der Benutzer auf den Rechten Pfeil, wird automatisch auf das rechte Bild gewechselt.<br>
In dem unteren dunkelblauen Fußbanner befinden sich rechts neben der Adresse verschiedene Buttons. Über all diese gelangt man auf die entsprechende Seite. Der Button "Über uns" navigiert einen auf die Seite "Über uns". Wenn man auf den Button "Kontakt drückt", kommt man auf die Seite "Kontakt". Über den Button "Geschäftsbedingungen" auf die Seite, die die Geschäftsbedingungen des Hotels beinhaltet, nicht in diesem Mockup enthalten. Auch die Button "Facebook", "Twitter" und "Instagram" führen einen auf die jeweilige Facebook, Twitter beziehungsweise Instagram Seite des Hotels. Dies ist ebenfalls nicht Bestandteil des UI Mockups. Auf der rechten Seite des Fußbanners befindet sich ein Feld, in welches man seine Emailadresse angeben kann, wenn man sich für einen Newsletter des Hotels anmelden möchte. Der Prozess des Eintragen der Emails und die weiteren Schritte danach sind auch nicht Bestadteil des Mockups. Würde man seine Emailadresse eingeben, dann würde man, wenn man auf den "Ok" Button nebenan drückt, automatisch für den Newsletter angemeldet sein.<br>
<img width="395" alt="image" src="https://user-images.githubusercontent.com/128059135/236660604-c648ded5-659d-48ad-b617-2608b8ba7d93.png">


### **Räume**<br>
Diese Übersicht ist Bestandteil davon, wenn man eine Buchung vornehmen möchte. Dies ist auf der oberen Navigationsleiste zu erkennen, denn "Zimmer" ist nun hervorgehoben. Über alle diese vier Button, "Home", "Zimmer", "Kontakt", "Über uns", lässt sich zu den jeweiligen Seiten navigieren. Wenn man beispielsweise auf "Home" drückt, gelangt man zu der oben beschriebenen "Homepage". Links oben in der Ecke befinden sich die deutsch und amerikanische Flagge. Drückt man auf die deutsche Flagge erscheint die selbe Seite in deutsch und drückt man auf die amerikanische Flagge, dann erscheint die Seite in englischer Sprache. Standardmäßig wird die Seite in deutsch geladen. Dieser Prozess ist nicht Bestandteil des UI-Mockups.Drückt man auf den Button "hier buchen", der sich in der unteren Hälfte des Bildschirms befindet, gelangt man auf die Seite "Scroll von Räume 1". Wenn man auf den Pfeil in der unteren Mitte drückt, gelangt man auf die Seite "Kontakt".<br>
<img width="317" alt="image" src="https://user-images.githubusercontent.com/128059135/236661746-d51008c1-1379-4dad-8093-366060801965.png">


### **Scroll von Räume 1**<br>
Auf diese Seite gelangt man, sobald man auf den Seiten "Homepage" oder "Räume" auf den Button "hier buchen" gedrückt hat. Diese Seite liefert eine Übersicht über alle Räume, die man in dem Hotel buchen kann. Über den Pfeil oben links in der Ecke gelangt man zurück auf die Seite "Pakete". <br> Die Gesamtdarstellung der Zimmer gliedert sich jeweils in den Zimmernamen, eine kurze Beschreibung dessen, rechts ein Bild dazu und unter der Zimmerbeschreibung ein Button mit dem Namen "Explore". Wenn man auf diesen drückt, gelangt man auf die Seite "Einzelner Raum Übersicht". <br>
Rechts neben den Zimmern befindet sich ein Scrollregler. Wenn man diesen betätigt, gelangt man auf den unteren Teil der Seite, in diesem Fall "Scroll von Räume 2".
In dem unteren dunkelblauen Fußbanner befindet sich rechts neben der Adresse verschiedene Buttons. Über jeden von diese gelangt man auf die entsprechende Seite. Der Button "Über uns" navigiert einen auf die Seite "Über uns". Wenn man auf den Button "Kontakt" drückt, kommt man auf die Seite "Kontakt". Über den Button "Geschäftsbedingungen" auf die Seite, die die Geschäftsbedingungen des Hotels beinhaltet, nicht in diesem Mockup enthalten. Auch die Button "Facebook", "Twitter" und "Instagram" führen einen auf die jeweilige Facebook, Twitter beziehungsweise Instagram Seite des Hotels. Dies ist ebenfalls nicht Bestandteil des UI Mockups. 
Auf der rechten Seite des Fußbanners befindet sich ein Feld, in welches man seine Emailadresse angeben kann, wenn man sich für einen Newsletter des Hotels anmelden möchte. Der Prozess des Eintragen der Emails und die weiteren Schritte danach sind auch nicht Bestadteil des Mockups. Würde man seine Emailadresse eingeben, dann würde man, wenn man auf den "Ok" Button nebenan drückt, automatisch für den Newsletter angemeldet sein.<br>
<img width="394" alt="image" src="https://user-images.githubusercontent.com/128059135/236660624-8cec7388-7cdc-437a-8ff7-8e05e42cd711.png">


### **Scroll von Räume 2**<br>
Diese Seite verfügt über die gleichen Informationen und Fähigkeiten wie "Scroll von Räume 1".<br>
Wenn man den Schieberegler nach oben verschiebt, gelangt man auf die Seite "Scroll von Räume 1". Wenn man ihn nach unten verschiebt, erhält man die Zimmerdarstellung, wie sie auf dieser Seite ist noch zu Familienzimmern, die in dem Hotel angeboten werden, aber nicht Bestandteil dieses Mockups sind.<br>
<img width="397" alt="image" src="https://user-images.githubusercontent.com/128059135/236660635-21d234cd-526b-433a-8ae9-1f210de5d6fb.png">


### **Einzelner Raum Übersicht**<br>
Auf diese Seite gelangt man, wenn man auf den Seiten "Scroll von Räume 1" und "Scroll von Räume 2" auf den Button "Explore" drückt. Auf dieser Seite, "Einzelner Raum Übersicht", erhält man eine Übersicht über den Raum. Auf der oberen linken Seite befinden sich Bilder zum Zimmer, auf die man nicht weiter drücken kann, um sie zu vergrößern. Untendrunter befindet sich eine Beschreibung zu dem Zimmer. Drückt man auf "Preise" beziehungsweise "Rezension" gelangt man auf die Seite "Einzelner Raum Übersicht Preise" beziehungsweise "Einzelner Raum Übersicht Rezension".<br>
Rechtsangeordnet auf dieser Seite befinden sich Fenster, in denen man Daten zu seiner Buchung auswählen kann. Wenn man auf dem Kalender auf ein Datum drückt, wird automatisch das sich oben drüber erkennbare Feld "Check-in" mit dem auf dem Kalender ausgewählten Datum ausgewählt. Wenn man anschließend auf ein anderes Datum drückt, wird automatisch das "Check-out" Feld mit diesem Datum ausgefüllt. Bei dem Kalender kann man über die Pfeile links und rechts neben den Monatsnamen jeweils einen Monat vor beziehungsweise zurück navigieren. Unter dem Kalender wird einem für den ausgewählten Zeitraum die Anzahl der freien Zimmer angezeigt.<br>
Unterhalb dessen befinden sich vier Felder, in denen man Angaben zu den Gästen treffen kann. In dem Feld "Erwachsene" gibt man die Anzahl der Erwachsenen an, die dieses Zimmer belegen wollen. Drückt man auf das Feld drauf, dann kann man hier eine Zahl eingeben. Wenn man Kinder hat, die älter als vier sind, wird die Anzahl von denen in das Feld "Kinder ab 4" eingetragen. Drückt man auf das Feld drauf, dann kann man hier eine Zahl eingeben. In dem Feld "Verpflegung" kann man auswählen, welche Verpflegung man auswählen möchte, wie Voll- oder Halbpension. Diese Auswahl ist nicht Bestandteil dieses UI-Mockups. <br>
In dem Feld "Paket" kann man zusätzlich auswählen, ob man ein Weinpaket erhalten möchte oder nicht. Dies beschreibt unsere Schnittstelle zu der Gruppe Merlot, die eine Software für ein Weingut entwickeln. Wenn man auf das Feld "Paket" drückt, dann erscheint ein Feld mit einer Auswahlseite welchen Wein man bestellen möchte. Dies ist nicht Bestandteil des Mockups. Sobald der Kunde seine Buchung abgeschlossen hat, wird nachdem die Buchung in dem Hotel eingegangen ist, automatisch eine Mail an das Weingut geschickt, bei welchem das Hotel den entsprechenden Wein bestellt. Diese Mail beinhaltet den Wein der angefordert wurde, und den Zeitpunkt zu welchem der Wein benötigt wird, sprich das Anreisedatum des Gastes. Sobald das Weingut eine Nachricht vom Hotel mit dem georderten Wein erhalten hat, bereitet es diesen vor und ungefähr zwei Tage vor dem benötigten Zeitpunkt wird dieser von einem Mitarbeiter des Hotels abgeholt. Genauere Informationen zur Schnittstelle sind unter der Überschrift "Schnittstelle" zu finden.<br> 
Möchte der Kunde, nachdem er alle Daten eingegeben hat, das Zimmer buchen, muss er auf den Button "Weiter zur Zahlung" drücken. So gelangt er auf die Seite "Zahlung und Daten Kunde". Im Falle, dass Felder auf der Seite nicht ausgefüllt wurden, werden diese rot markiert und der Kunde aufgefordert, die Felder auszufüllen, damit er das Zimmer buchen kann. Diese Fehlermeldung ist nicht Bestandteil des UI Mockups.<br>
In dem unteren dunkelblauen Fußbanner befindet sich rechts neben der Adresse verschiedene Buttons. Über alle diese gelangt man auf die entsprechende Seite. Der Button "Über uns" navigiert einen auf die Seite "Über uns". Wenn man auf den Button "Kontakt drückt", kommt man auf die Seite "Kontakt". Über den Button "Geschäftsbedingungen" auf die Seite, die die Geschäftsbedingungen des Hotels beinhaltet, nicht in diesem Mockup enthalten. Auch die Button "Facebook", "Twitter" und "Instagram" führen einen auf die jeweilige Facebook, Twitter beziehungsweise Instagram Seite des Hotels. Dies ist ebenfalls nicht Bestandteil des UI Mockups. Auf der rechten Seite des Fußbanners befindet sich ein Feld, in welches man seine Emailadresse angeben kann, wenn man sich für einen Newsletter des Hotels anmelden möchte. Der Prozess des Eintragen der Emails und die weiteren Schritte danach sind auch nicht Bestadteil des Mockups. Würde man seine Emailadresse eingeben, dann würde man, wenn man auf den "Ok" Button nebenan drückt, automatisch für den Newsletter angemeldet sein.<br>
<img width="394" alt="image" src="https://user-images.githubusercontent.com/128059135/236660656-cd2073c2-c182-471c-89aa-a72a606a4ddd.png">


### **Einzelner Raum Übersicht Preise**<br>
Diese Seite entspricht der Seite "Einzelner Raum Übersicht". Somit sind auch alle Möglichkeiten und Interaktionen auf diesen beiden Seiten identisch. Der einzige Unterschied ist, dass nun bei der Zimmerübersicht Informationen zu den Preisen stehen. Drückt man auf "Beschreibung" beziehungsweise "Rezension" gelangt man auf die Seite "Einzelner Raum Übersicht" beziehungsweise "Einzelner Raum Übersicht Rezension".<br>
<img width="393" alt="image" src="https://user-images.githubusercontent.com/128059135/236660665-4ebefcfc-9be3-40dd-8cfb-eef12beebb89.png">


### **Einzelner Raum Übersicht Rezension**<br>
Diese Seite entspricht der Seite "Einzelner Raum Übersicht". Somit sind auch alle Möglichkeiten und Interaktionen auf diesen beiden Seiten identisch. Der einzige Unterschied ist, dass nun bei der Zimmerübersicht Rezensionen aufgelistet sind. Drückt man auf "Beschreibung" beziehungsweise "Preise" gelangt man auf die Seite "Einzelner Raum Übersicht" beziehungsweise "Einzelner Raum Übersicht Preise".<br> Oben in diesem Bereich sind die Bewertungen zu diesem Zimmer in sechs Kategorien aufgeteilt, wo für den Benutzer nichts weiter interaktiv ist. Im unteren Bereich sind Kundenbewertungen aufgelistet. Als Benutzer der Seite kann man auf den rechten blauen Pfeil drücken, um so durch die Bewertungen durch klicken zu können.<br>
<img width="398" alt="image" src="https://user-images.githubusercontent.com/128059135/236660677-dc8ec500-2d4f-4247-ae2a-e4cda60151b8.png">



### **Zahlung und Daten Kunde**<br>
Auf dieser Seite gelangt der Kunde über die Seiten "Einzelner Raum Übersicht", "Einzelner Raum Übersicht Preise" beziehungsweise "Einzelner Raum Übersicht Rezension". Hier hat er alle angegebenen Felder auszufüllen. Ganz oben gibt es ein Feld mit der Inschrift "Prüfen Sie die aktuellen COVID-19 Informationen vor Ihrem Aufenthalt. Klicken Sie hier". Wenn der Kunde auf dieses Feld drückt, wird er auf eine entsprechende Übersichtsseite navigiert, auf der er alle Informationen zu Covid-19 erhält. Diese Seite ist nicht Bestandteil des Mockups. <br>
Unten drunter befindet sich ein Feld, in welchem nochmal der Name des zuvor ausgewählten Zimmers beschrieben ist. Auf der rechten Hälfte der Seite sind die Anreise- und Abreisedaten sowie eine Preisübersicht zu sehen, die über keine weiteren Funktionen verfügen.<br>
Auf der linken Hälfte ist der Kunde angehalten Angaben zu seiner Person zu machen, indem er alle Felder entsprechend der Überschrift ausfüllt. Bei der Angabe der Handynummer ist standardmäßig Deutschland als Vorwahl ausgewählt. Möchte der Kunde allerdings eine andere Vorwahl auswählen, so muss er auf den sich neben der Rufnummer befindlichen Pfeil drücken. In diesem Fall erscheint ein Dropdown-Liste, bei welcher der Kunde eine Vorwahl aus einem anderen Land auswählen kann. Dieser Prozess ist nicht Bestandteil des UI Mockups.<br>
Im unteren Teil der Seite muss der Kunde noch Informationen zu der ausgewählten Zahlungsmethode angeben. In diesem Fall ist die Kreditkarte ausgewählt. Der Kunde gibt in die obersten Felder seine Kartennummer ein. Sobald die ersten vier Zahlen in dem ersten Kästchen drin stehen, springt das System automatisch auf das zweite Kästchen und der Kunde gibt hier die weitere Reihenfolge seiner Kreditkartennummer ein. Dies ist auch das Vorgehen für die nächsten drei Kästchen. Die nächsten beiden Felder muss der Kunde durch ein Klick auf das Feld entsprechend der Überschrift ausfüllen. Bei dem Reiter Ablaufdatum, wählt der Kunde über eine Dropdown-Liste jeweils den Monat und das Ablaufjahr der Kreditkarte aus. Diese Dropdown-Liste ist nicht Bestandteil des UI-Mockups. In die unteren beiden Felder gibt der Kunde jeweils den Sicherheitscode der Kreditkarte und den Rechnungszipcode ein.<br>
Möchte der Kunde mit Paypal, vor Ort bezahlen oder eine Überweisung tätigen, so muss er auf den jeweiligen Namen drücken. So muss er entsprechend der Zahlungsmethode "Debit/Kreditkarte" die korrekten Angaben treffen. Dies ist nicht Bestandteil des UI Mockups.<br>
Im unteren Teil der Seite befinden sich noch zusätzliche Informationen zur Buchung, die nicht weiter mit Interaktionen für den Kunden verbunden sind. <br>
Unterhalb dessen befinden sich zwei Zeilen, in denen geschrieben steht, dass man sich bei Buchung des Zimmers den Nutzungsbedingungen, Private Statement und Regeln und Einschränkungen zustimmt. "Private Statement", "Regeln und Einschränkungen" sowie "Nutzungsbedingungen" sind blau markiert. Wenn ein Kunde auf einen dieser Begriffe drückt, wird er auf eine weitere Internetseite navigiert, auf welcher die genauen Informationen zu jeweils allen drei Punkten gelistet sind. Dies ist nicht Bestandteil des UI Mockups.<br>
Über den Button "Hier buchen" kann der Kunde seine Buchung abschließen. Die Zahlungsdaten werden von dem System auf Richtigkeit geprüft. Sollten hier Daten fälschlich und/oder auf der ganzen Seite Felder nicht ausgefüllt sein, dann wird die Buchung noch nicht abgeschlossen. Die Felder mit den falschen Angaben beziehungsweise die leeren Felder werden rot markiert und der Kunde wird erneut aufgefordert diese auszufüllen. Im Anschluss daran kann er erneut auf den Button "Hier buchen" drücken. Dieser Prozess ist nicht Bestandteil des UI Mockups. <br> Möchte der Kunde doch nicht buchen, so hat er die Möglichkeit unten rechts in der Ecke auf "Zurück" beziehungsweise "Abbruch" zu drücken. Drückt er auf "Zurück", gelangt er auf die Seite "Einzelner Raum Übersicht". Drückt er auf "Abbruch" gelangt er auf die Seite "Scroll von Räume 1".
In dem unteren dunkelblauen Fußbanner befindet sich rechts neben der Adresse verschiedene Buttons. Über alle diese gelangt man auf die entsprechende Seite. Der Button "Über uns" navigiert einen auf die Seite "Über uns". Wenn man auf den Button "Kontakt drückt", kommt man auf die Seite "Kontakt". Über den Button "Geschäftsbedingungen" auf die Seite, die die Geschäftsbedingungen des Hotels beinhaltet, nicht in diesem Mockup enthalten. Auch die Button "Facebook", "Twitter" und "Instagram" führen einen auf die jeweilige Facebook, Twitter beziehungsweise Instagram Seite des Hotels. Dies ist ebenfalls nicht Bestandteil des UI Mockups. Auf der rechten Seite des Fußbanners befindet sich ein Feld, in welches man seine Emailadresse angeben kann, wenn man sich für einen Newsletter des Hotels anmelden möchte. Der Prozess des Eintragen der Emails und die weiteren Schritte danach sind auch nicht Bestadteil des Mockups. Würde man seine Emailadresse eingeben, dann würde man, wenn man auf den "Ok" Button nebenan drückt, automatisch für den Newsletter angemeldet sein.<br>
<img width="384" alt="image" src="https://user-images.githubusercontent.com/128059135/236660695-a192f009-1155-4556-a07e-6d2f7fea6442.png">



### **Buchungsbestätigung**<br>
Auf diese Seite gelangt der Kunde, sobald er auf der Seite "Zahlung und Daten Kunde" auf den Button "Hier buchen" gedrückt hat. Auf der linken Seite befindet sich ein Text, in welchem geschrieben ist, dass die Buchung erfolgreich abgeschlossen wurde und der Kunde nun per Mail eine Bestätigung erhält. Rechts davon befindet sich ein Bild, über welches man keine weiteren Interaktionen vornehmen kann. In der oberen rechten Ecke ist die Navigationsleiste mit den Reitern "Home", "Zimmer", "Kontakt" und "Über uns". Wenn man auf einen dieser Button drückt, gelangt man wieder auf die jeweiligen Seiten.<br> Links oben in der Ecke befinden sich die deutsch und amerikanische Flagge. Drückt man auf die deutsche Flagge erscheint die selbe Seite in deutsch und drückt man auf die amerikanische Flagge, dann erscheint die Seite in englischer Sprache. Standardmäßig wird die Seite in deutsch geladen. Dieser Prozess ist nicht Bestandteil des UI-Mockups.
In dem unteren dunkelblauen Fußbanner befindet sich rechts neben der Adresse verschiedene Buttons. Über alle diese gelangt man auf die entsprechende Seite. Der Button "Über uns" navigiert einen auf die Seite "Über uns". Wenn man auf den Button "Kontakt drückt", kommt man auf die Seite "Kontakt". Über den Button "Geschäftsbedingungen" auf die Seite, die die Geschäftsbedingungen des Hotels beinhaltet, nicht in diesem Mockup enthalten. Auch die Button "Facebook", "Twitter" und "Instagram" führen einen auf die jeweilige Facebook, Twitter beziehungsweise Instagram Seite des Hotels. Dies ist ebenfalls nicht Bestandteil des UI Mockups. Auf der rechten Seite des Fußbanners befindet sich ein Feld, in welches man seine Emailadresse angeben kann, wenn man sich für einen Newsletter des Hotels anmelden möchte. Der Prozess des Eintragen der Emails und die weiteren Schritte danach sind auch nicht Bestadteil des Mockups. Würde man seine Emailadresse eingeben, dann würde man, wenn man auf den "Ok" Button nebenan drückt, automatisch für den Newsletter angemeldet sein.<br>
<img width="385" alt="image" src="https://user-images.githubusercontent.com/128059135/236660714-f8085eaf-bd4c-47a8-bc77-7ac133f00480.png">


### **Pakete**<br>
Diese Seite gibt einem einen Überblick über die angebotenen Pakete.<br> In der oberen rechten Ecke befindet sich die Navigationsleiste mit den Reitern "Home", "Zimmer", "Kontakt" und "Über uns". Wenn man auf einen dieser Button drückt, gelangt man auf die jeweiligen Seiten.<br> Links oben in der Ecke befinden sich die deutsch und amerikanische Flagge. Drückt man auf die deutsche Flagge erscheint die selbe Seite in deutsch und drückt man auf die amerikanische Flagge, dann erscheint die Seite in englischer Sprache. Standardmäßig wird die Seite in deutsch geladen. Dieser Prozess ist nicht Bestandteil des UI-Mockups.
In der Mitte der Seite befindet sich ein Schriftzug, der über keine weiteren Funktionen verfügt. Unten auf der Seite befindet sich ein Button "hier buchen" und ein Pfeil der nach unten zeigt. Sobald man auf diesen Pfeil drückt, wird man auf der Seite nach unten zu der Seite "Scroll von Pakete" navigiert. Wenn man auf den Button "hier buchen" drückt, gelangt man auf die Seite "Scroll von Räume 1".<br>
<img width="485" alt="image" src="https://user-images.githubusercontent.com/128059135/236660726-c76eb02c-2b6d-4134-847e-b81b9583e407.png">


### **Scroll von Pakete**<br>
Diese Seite bietet eine Übersicht von den vom Hotel angebotenen Paketen. Über den Pfeil oben links in der Ecke gelangt man zurück auf die Seite "Pakete". Mittels der Bedienung der Pfeile in mitten der Seite lassen sich die verschiedenen Pakete anzeigen. Automatisch ändert sich somit auch Schriftzug und das Bild oberhalb beider Pfeile entsprechend dem angebotenen Paket. Dieser Prozess ist nicht Bestandteil des UI Mockups. In dem unteren dunkelblauen Fußbanner befindet sich rechts neben der Adresse verschiedene Buttons. Über alle diese gelangt man auf die entsprechende Seite. Der Button "Über uns" navigiert einen auf die Seite "Über uns". Wenn man auf den Button "Kontakt drückt", kommt man auf die Seite "Kontakt". Über den Button "Geschäftsbedingungen" auf die Seite, die die Geschäftsbedingungen des Hotels beinhaltet, nicht in diesem Mockup enthalten. Auch die Button "Facebook", "Twitter" und "Instagram" führen einen auf die jeweilige Facebook, Twitter beziehungsweise Instagram Seite des Hotels. Dies ist ebenfalls nicht Bestandteil des UI Mockups. Auf der rechten Seite des Fußbanners befindet sich ein Feld, in welches man seine Emailadresse angeben kann, wenn man sich für einen Newsletter des Hotels anmelden möchte. Der Prozess des Eintragen der Emails und die weiteren Schritte danach sind auch nicht Bestadteil des Mockups. Würde man seine Emailadresse eingeben, dann würde man, wenn man auf den "Ok" Button nebenan drückt, automatisch für den Newsletter angemeldet sein.<br>
<img width="484" alt="image" src="https://user-images.githubusercontent.com/128059135/236660734-b09360a7-63c6-4fc1-bf59-3ea619c76842.png">


### **Kontakt**<br>
Diese Seite gibt einem die Möglichkeit Kontakt zum Hotel aufzunehmen. Dies lässt sich auf der oberen Navigationsleiste erkennen, da nun "Kontakt" hervorgehoben ist. Über diese Navigationsleiste lässt es sich auf die anderen Seiten navigieren, in dem man jeweils auf die Wörter "Home", "Zimmer", "Pakete" beziehungsweise "Über uns" drückt. Links oben in der Ecke befinden sich die deutsch und amerikanische Flagge. Drückt man auf die deutsche Flagge erscheint die selbe Seite in deutsch und drückt man auf die amerikanische Flagge, dann erscheint die Seite in englischer Sprache. Standardmäßig wird die Seite in deutsch geladen. Dieser Prozess ist nicht Bestandteil des UI-Mockups.Auf der linken Hälfte der Seite befinden sich in der oberen Hälfte Informationen zu dem Hotel "Auf dem Weinberg". Darunter ist die Adresse des Hotels angezeigt. Über den Schriftzug "Karte hier" gelangt man zu einer Straßenkarte, auf welcher die Adresse durch eine Stecknadel markiert ist. Dies ist nicht Bestandteil des Mockups** <br>
Weiter ist auf der linken Seite die Telefonnummer und Emailadresse des Hotels notiert.<br>
Auf der rechten Hälfte dieser Seite befindet sich ein Feld mit der Überschrift "Name". Hier kann man als Besucher dieser Website seinen Vor- und Nachnamen in das Feld eintragen. In das Feld unter der Überschrift "Email" kann man seine Emailadresse angeben und unter der Überschrift "Nachricht" befindet sich ein Eingabefeld, in welches man dem Hotel eine Nachricht hinterlassen kann. Über den sich in der unteren rechten Ecke befindlichen Button "Abschicken", wird die davor eingegeben Nachricht an das Hotel geschickt. Wenn nicht alle drei soeben beschriebenen Felder ausgefüllt sind, wird eine Fehlermeldung geworfen, die allerdings nicht in diesem Mockup enthalten ist. Sobald die in dem Hotel eingegangene Nachricht gelesen und bearbeitet wurde, erhält der Kunde eine Antwort auf die von ihm angegeben Emailadresse. Dies wurde ebenfalls nicht im UI Mockup implementiert<br>
In dem unteren dunkelblauen Fußbanner befindet sich rechts neben der Adresse verschiedene Buttons. Über alle diese gelangt man auf die entsprechende Seite. Der Button "Über uns" navigiert einen auf die Seite "Über uns". Wenn man auf den Button "Kontakt drückt", kommt man auf die Seite "Kontakt". Über den Button "Geschäftsbedingungen" auf die Seite, die die Geschäftsbedingungen des Hotels beinhaltet, nicht in diesem Mockup enthalten. Auch die Button "Facebook", "Twitter" und "Instagram" führen einen auf die jeweilige Facebook, Twitter beziehungsweise Instagram Seite des Hotels. Dies ist ebenfalls nicht Bestandteil des UI Mockups. Auf der rechten Seite des Fußbanners befindet sich ein Feld, in welches man seine Emailadresse angeben kann, wenn man sich für einen Newsletter des Hotels anmelden möchte. Der Prozess des Eintragen der Emails und die weiteren Schritte danach sind auch nicht Bestadteil des Mockups. Würde man seine Emailadresse eingeben, dann würde man, wenn man auf den "Ok" Button nebenan drückt, automatisch für den Newsletter angemeldet sein.<br>
<img width="411" alt="image" src="https://user-images.githubusercontent.com/128059135/236660740-c7e5365b-e3d2-46fc-ba02-008b2e0d3d46.png">


### **Über uns**<br>
Auf dieser Seite findet der Kunde wesentliche Informationen zu dem Hotel. Über diese Navigationsleiste lässt es sich auf die anderen Seiten navigieren, in dem man jeweils auf die Wörter "Home", "Zimmer", "Pakete" beziehungsweise "Kontakt" drückt. Ansonsten bietet die Seite eine Zusammenfassung der Kundenrezensionen, sowie was das Hotel bietet. Links oben in der Ecke befinden sich die deutsch und amerikanische Flagge. Drückt man auf die deutsche Flagge erscheint die selbe Seite in deutsch und drückt man auf die amerikanische Flagge, dann erscheint die Seite in englischer Sprache. Standardmäßig wird die Seite in deutsch geladen. Dieser Prozess ist nicht Bestandteil des UI-Mockups. Zusätzliche Interaktionen, die der Benutzer auf der Seite vornehmen kann gibt es  bis auf den Fußbanner nicht.
Auf diesem befinden sich rechts neben der Adresse verschiedene Buttons. Über alle diese gelangt man auf die entsprechende Seite. Der Button "Über uns" navigiert einen auf die Seite "Über uns". Wenn man auf den Button "Kontakt drückt", kommt man auf die Seite "Kontakt". Über den Button "Geschäftsbedingungen" auf die Seite, die die Geschäftsbedingungen des Hotels beinhaltet, nicht in diesem Mockup enthalten. Auch die Button "Facebook", "Twitter" und "Instagram" führen einen auf die jeweilige Facebook, Twitter beziehungsweise Instagram Seite des Hotels. Dies ist ebenfalls nicht Bestandteil des UI Mockups. Auf der rechten Seite des Fußbanners befindet sich ein Feld, in welches man seine Emailadresse angeben kann, wenn man sich für einen Newsletter des Hotels anmelden möchte. Der Prozess des Eintragen der Emails und die weiteren Schritte danach sind auch nicht Bestadteil des Mockups. Würde man seine Emailadresse eingeben, dann würde man, wenn man auf den "Ok" Button nebenan drückt, automatisch für den Newsletter angemeldet sein.<br>
<img width="413" alt="image" src="https://user-images.githubusercontent.com/128059135/236660746-37df8007-4f4e-426a-ad73-950691bbdaba.png">




***
## UI für das Hotel
Im folgenden wird die Benutzeroberfläche des Systems für den Administrator des Hotels "Auf dem Weinberg" beschrieben. Die folgenden Unterüberschriften beschreiben die einzelnen Seiten, wie sie in Figma, die Software, die zum Erstellen von Prototypen UI Design verwendet wurde, betitelt wurden. [Figma UI Mockup für das Hotel](https://www.figma.com/file/BJrwWyqqZSeGQ480g8mPsx/UI-für-das-Hotel?type=design&node-id=0-1&t=YhvmmbQB1MKSeV7y-0)


### **Login Falsch**<br>
Diese Seite zeigt symbolisch was passiert wenn man sich mit seinem falschen Benutzernamen beziehungsweise Passwort anmelden möchte. Drückt man auf den Button "Login" gelangt man auf die Seite "Login Falsch Warnung".<br>
<img width="296" alt="image" src="https://user-images.githubusercontent.com/128059135/236660943-a0c4227d-7d0f-44f4-b0b0-9eab50ddd6d7.png">


### **Login Falsch Warnung**<br>
Diese Seite zeigt einem, dass man bei falscher Eingabe des Benutzernamens beziehungsweise Passworts einen neuen Versuch starten muss, um sich anzumelden.
Über einen Klick auf "Versuchen Sie es erneut" wird man zurück auf die Seite "Login" navigiert. Über einen Klick auf "Passwort vergessen" gelangt man auf die Seite "Passwort vergessen".<br>
<img width="298" alt="image" src="https://user-images.githubusercontent.com/128059135/236660979-a57ebf05-6a53-4baf-8898-a6d414f54ead.png">


### **Login**<br>
Dies ist die Startseite des Systems, wenn der Admin auf jenes zugreifen möchte. In das obere Feld muss der Admin seinen Benutzernamen für das System eintragen und in das untere Feld das dazugehörige Passwort. Anschließend kann er auf den Button "Login" drücken und gelangt so auf die Seite "Übersichtskalender frei". Wenn er sein Passwort vergessen hat, hat er die Möglichkeit auf den Schriftzug "Passwort vergessen" zu drücken. Dann gelangt er auf die Seite "Passwort vergessen".<br>
<img width="296" alt="image" src="https://user-images.githubusercontent.com/128059135/236661007-dd217f6a-4f4a-4db8-9fc4-e8300931b68b.png">


### **Passwort vergessen**<br>
Auf diese Seite stößt der Benutzer des Systems, wenn er auf der Seite "Login" auf den Schriftzug "Passwort vergessen" gedrückt hat. <br>
Auf dieser Seite hat er dann zwei Felder auszufüllen. Zum einen den Mädchennamen seiner Mutter und zum anderen seine Emailadresse. Wenn er beide Felder ausgefüllt hat, kann er auf den Button "Zurücksetzen" drücken. In diesem Moment bekommt der Benutzer des Systems auf seine angegebene Emailadresse einen Link, über welchen er sein Passwort zurücksetzen kann. Dieser Prozess ist nicht Bestandteil des UI Mockups. Wenn man auf den Button "Zurücksetzen" drückt, gelangt man ebenfalls auf die Seite "Login" zurück. Unten links auf der Seite befindet sich ein Pfeilsymbol. Wenn man dieses drückt, wird man ebenfalls zurück auf die Seite "Login" navigiert.<br>
<img width="298" alt="image" src="https://user-images.githubusercontent.com/128059135/236661017-8106bb63-0ca1-4671-8f6e-882129b4100a.png">


### **Übersichtskalender frei**<br>
Diese Seite stellt die Startseite dar, wenn der Benutzer des Systems sich erfolgreich angemeldet hat. Auf der linken Seite befindet sich die Navigationsleiste, über welche der Benutzer auf die verschiedenen Punkte gelangen kann. Dies bedeutet, wenn er eines der Wörter "Räume", "Gäste", "Putzkalender", "Einstellungen" oder "Mitarbeiter" drückt, wird er auf die passende Seite navigiert. Unten links hat befindet sich ein Button "Logout". Drückt der Benutzer auf diesen, gelangt er wieder auf den Startbildschirm "Login". <br>
Im rechten Bereich der Seite ist eine Übersicht über alle freien Zimmer in dem Hotel dargestellt.<br>
Über die obere Leiste hat der Benutzer die Möglichkeit nach verschiedenen Eigenschaften von den Zimmern zu filtern. Dies bedeutet, das er zwischen den verschiedenen Zimmertypen wechseln kann, indem er auf den Pfeil neben dem Wort "Einzelzimmer" drückt. Dieser Prozess ist nicht Bestandteil des UI Mockups. Über die Buttons, in welchen jeweils ein Datum eingetragen ist, kann der Benutzer den Zeitraum auswählen, in welchem er nach Zimmern suchen möchte. Auch hier dienen die Pfeile dazu den passenden Zeitraum auszuwählen. Dieser Prozess ist ebenfalls nicht Bestandteil des UI Mockups. Weiter gibt es den Button "frei". Über diesen kann der Benutzer sowohl nach freien, als auch belegten Zimmern in dem Hotel filtern. Drückt der Benutzer auf den Pfeil, wird er auf die Seite "Übersichtskalender frei Filter" geleitet. <br>
Oben in der Leiste befindet sich ein Feld namens "Suche nach Buchungs-ID". Wenn der Benutzer in jenes Feld eine Buchungs-ID eingibt, wird ihm das Zimmer, welches der Buchungs-ID zugeordnet ist, angezeigt. Dieser Prozess ist nicht Bestandteil des UI-Mockups. Rechts auf der Seite oben befindet sich ein Button mit einem Plussymbol. Wird dieses gedrückt, hat der Benutzer die Möglichkeit eine neue Buchung anzulegen. Der Benutzer wird auf die Seite "Buchung anlegen Paypal" navigiert.<br>
Im unteren Bereich befinden sich verschiedene Jahre, mit der Vorauswahl 2023, was sich an dem blau hervorgehobenen Feld erkennen lässt. Unten drunter sind die verschiedenen Monate gelistet, mit der Vorauswahl April, ebenfalls blau hervorgehoben. Der ausgewählte Zeitraum lässt sich an den farblich hervorgehobenen Tage erkennen. Über diese drei beschriebenen Zeilen lässt sich ebenfalls, der Zeitraum bestimmen, in welchem der Benutzer des Systems nach einem Zimmer suchen möchte. Dies kann er über das Anklicken auf ein Jahr, Monat beziehungsweise Zahlen/Daten tun. Dieser Prozess ist nicht Bestandteil des UI Mockups.<br>
Im linken unteren Bereich werden bei getroffener Auswahl an Zimmertyp, Daten und freiem Zustand, alle freien Zimmer angezeigt, die in diesem Zeitraum nicht belegt sind.<br>
<img width="340" alt="image" src="https://user-images.githubusercontent.com/128059135/236661032-fb3c7ffd-038d-4267-9cba-081c8b405871.png">


### **Übersichtskalender frei Filter**<br>
Möchte der Benutzer sich alle belegten Zimmer des Hotels gefiltert nach Zimmertyp und Datum anzeigen, wird er auf diese Seite navigiert, wo er die Auswahl zwischen "frei" und "belegt" hat.<br>
Ansonsten sind alle Funktionen und Eigenschaften identisch zu denen auf der Seite "Übersichtskalender frei".<br>
<img width="550" alt="image" src="https://user-images.githubusercontent.com/128059135/236661162-3c74a136-5b7c-4c21-ad30-d86b7091a3ba.png">


### **Übersichtskalender belegt**<br>
Diese Seite zeigt dem Benutzer alle belegten Zimmer in dem gefilterten Zeitraum an.<br>
Auf der linken Seite befindet sich die Navigationsleiste, über welche der Benutzer auf die verschiedenen Punkte gelangen kann. Dies bedeutet, wenn er eines der Wörter "Räume", "Gäste", "Putzkalender", "Einstellungen" oder "Mitarbeiter" drückt, wird er auf die passende Seite navigiert. Unten links hat befindet sich ein Button "Logout". Drückt der Benutzer auf diesen, gelangt er wieder auf den Startbildschirm "Login". <br>
Über die obere Leiste hat der Benutzer die Möglichkeit nach verschiedenen Eigenschaften von den Zimmern zu filtern. Dies bedeutet, das er zwischen den verschiedenen Zimmertypen wechseln kann, indem er auf den Pfeil neben dem Wort "Einzelzimmer" drückt. Dieser Prozess ist nicht Bestandteil des UI Mockups. Über die Buttons, in welchen jeweils ein Datum eingetragen ist, kann der Benutzer den Zeitraum auswählen, in welchem er nach Zimmern suchen möchte. Auch hier dienen die Pfeile dazu den passenden Zeitraum auszuwählen. Dieser Prozess ist ebenfalls nicht Bestandteil des UI Mockups.<br>
Rechts befindet sich ein Plussymbol. Über dieses lässt sich eine neue Buchung hinzufügen. Der Benutzer gelangt so auf die Seite "Buchung anlegen Paypal".
Im unteren Bereich befinden sich verschiedene Jahre, mit der Vorauswahl 2023, was sich an dem blau hervorgehobenen Feld erkennen lässt. Unten drunter sind die verschiedenen Monate gelistet, mit der Vorauswahl April, ebenfalls blau hervorgehoben. Der ausgewählte Zeitraum lässt sich an den farblich hervorgehobenen Tage erkennen. Über diese drei beschriebenen Zeilen lässt sich ebenfalls, der Zeitraum bestimmen, in welchem der Benutzer des Systems nach einem Zimmer suchen möchte. Dies kann er über das Anklicken auf ein Jahr, Monat beziehungsweise Zahlen/Daten tun. Dieser Prozess ist nicht Bestandteil des UI Mockups.<br>
Alle Zimmer, welche zur Zeit belegt sind, werden auf der linken Seite angezeigt. Nebendran sind die zu diesem Zeitpunkt eingecheckten Personen gelistet. Drückt man auf eine dieser Personen drauf, werden einem auf der Seite "Buchung bearbeiten" die Buchungsdetails angezeigt. Möchte der Administrator eine Buchung löschen, kann er dies über das rechte Mülleimer Symbol machen.<br>
<img width="486" alt="image" src="https://user-images.githubusercontent.com/128059135/236661138-b77fe399-d370-4198-ab3b-eded1f37ca63.png">


### **Übersichtskalender belegt und gelöscht R14**<br>
Diese Seite verfügt über die gleichen Funktionen wie die Seite "Übersichtskalender belegt". Auf diese Seite gelangt man, sobald man eine Buchung auf der Seite "Übersichtskalender belegt" gedrückt hat.<br>
<img width="545" alt="image" src="https://user-images.githubusercontent.com/128059135/236661203-1fe95b89-a610-41ce-a2e1-c03f5ee71e6c.png">


### **Übersichtskalender belegt und gelöscht Antonio**<br>
Diese Seite verfügt über die gleichen Funktionen wie die Seite "Übersichtskalender belegt". Auf diese Seite gelangt man, sobald man eine Buchung auf der Seite "Übersichtskalender belegt" gedrückt hat.<br>
<img width="544" alt="image" src="https://user-images.githubusercontent.com/128059135/236661217-7bf018cc-6911-494b-9af1-baf98986eb8a.png">


### **Buchung bearbeiten**<br>
Auf dieser Seite lässt sich die Buchung bearbeiten. Die Navigationsleiste auf der linken Seite verfügt über die gleichen Funktionen wie in den Seiten zuvor bereits beschrieben. In den oberen Feldern lässt sich das Datum ändern, indem man in dem Kalender neue Daten auswählt. Rechts ist ein Feld "Einzelzimmer". Über den Schriftzug "hier Übersicht Einzelzimmer" gelangt man auf die Seite "Einzelzimmer Beschreibung Buchung". Weiter lässt sich die Raumnummer, Anzahl der Erwachsenen und Kinder, sowie die Art der Verpflegung und das Zusatzpaket anpassen, indem man in den passenden Feldern über den Pfeil die Auswahl ändert. Dieser Prozess ist nicht Bestandteil des UI Mockups.<br>
In dem unteren Bereich der Seite lassen sich die persönlichen Daten von dem Kunden anpassen, in dem man durch ein Klick in das Feld und die anschließende Bearbeitung dessen, die Kundendaten verändert. Dieser Prozess ist ebenfalls nicht Bestandteil des UI Mockups. Auf der rechten Seite wird die ausgewählte Zahlungsart angezeigt, welche sich wie die Kundendaten verändern lässt, was nicht Bestandteil des UI Mockups ist. Möchte der Admin des Systems im Anschluss die Buchung speichern, gibt es einen Button unten rechts "Buchung speichern". Die möglichen Änderungen werden übernommen und der Kunde gelangt auf die Seite "Übersichtskalender belegt".<br>
<img width="547" alt="image" src="https://user-images.githubusercontent.com/128059135/236661182-eafe7eb4-6c17-4ad1-966b-8b8f49f2c69e.png">


### **Einzelzimmer Beschreibung Buchung**<br>
Auf dieser Seite bekommt man Informationen über das Zimmer, welches ein Gast gebucht hat. Über ein Klick auf eines der Wörter auf der linken Navigationsleiste lässt es auf die verschiedenen Seiten navigieren. Rechts oben auf der Seite ist ein Pfeil, der nach links ausgerichtet ist, über welchen man zurück zur Seite "Buchung bearbeiten" kommt. Unter den Bildern vom Zimmer gibt es die Möglichkeit auf Preise zu drücken, wodurch man auf die Seite "Einzelzimmer Beschreibung Buchung Preis" navigiert wird.<br>
<img width="545" alt="image" src="https://user-images.githubusercontent.com/128059135/236661230-f22db30f-4f5f-4f92-ba94-9f0d0c326d26.png">

### **Einzelzimmer Beschreibung Buchung Preis**<br>
Auf dieser Seite bekommt man bei der Buchung eine Übersicht über die Preise für das ausgewählte Zimmer. Über den Pfeil oben rechts zurück kommt man wieder auf die Seite "Buchung bearbeiten". Drückt man auf "Beschreibung", wird man auf die Seite "Einzelzimmer Bescheibung Buchung" navigiert.<br>
<img width="493" alt="image" src="https://user-images.githubusercontent.com/128059135/236661426-b7a0765d-fa6f-4a37-9a33-5ae7896dee78.png">



### **Buchung anlegen Paypal**<br>
Auf dieser Seite hat der Admin des Systems die Möglichkeit eine Buchung anzulegen. Auf der linken Navigationsleiste wird man durch ein Klick auf das jeweilige Wort auf die dazugehörige Seite navigiert. Rechts kann der Benutzer das Check-in sowie das Check-out Datum für die neue Buchung festlegen. Dies bedeutet, dass er entweder zwei Daten in dem Kalender anklickt oder in dem Feld Check-in sowie Check-out ein Datum hineinschreibt. Ebenso hat er die Möglichkeit den Raumtyp auszuwählen, in dem er auf das entsprechende Feld drückt. Diese beiden Prozesse sind nicht Bestandteil des UI Mockups. Weiter kann der Admin die Raumnummer, sowie die Anzahl der Erwachsenen und der Kinder bestimmen. Er hat zusätzlich die Möglichkeit ein Verpflegungspaket für den Gast anzugeben sowie ob und welches Weinpaket der Gast haben möchte. <br>
Dies beschreibt unsere Schnittstelle zu der Gruppe Merlot, die eine Software für ein Weingut entwickeln. Wenn man auf das Feld "Paket" drückt, dann erscheint ein Feld mit einer Auswahlseite, welchen Wein man bestellen möchte. Dies ist nicht Bestandteil des Mockups. Sobald der Admin die Buchung abgeschlossen hat, wird automatisch eine Mail an das Weingut geschickt, bei welchem das Hotel den entsprechenden Wein bestellt. Diese Mail beinhaltet den Wein der angefordert wurde, und den Zeitpunkt zu welchem der Wein benötigt wird, sprich das Anreisedatum des Gastes. Sobald das Weingut eine Nachricht vom Hotel mit dem georderten Wein erhalten hat, bereitet es den Wein vor und ungefähr zwei Tage vor dem benötigten Zeitpunkt wird der Wein von einem Mitarbeiter des Hotels abgeholt. Genauere Informationen zur Schnittstelle sind unter der Überschrift "Schnittstelle" zu finden.<br> Im unteren Bereich muss der Admin den Vor- sowie Nachnamen des Gastes eintragen, sein Geburtsdatum, seine Handynummer, Emailadresse, und den Wohnort. Auf der rechten Seite kann er die passende Bezahlmethode für den Gast auswählen. Möchte er mit Paypal zahlen, sind bereits die Daten des Hotels angegeben, an wen der Gast das Geld schicken kann. Er könnte aber auch den QR Code scannen und erhält somit auch direkt gleich alle nötigen Informationen für die Zahlung. Eine andere Zahlungsmethode kann der Admin auwählen, indem er auf "Überweisung" beziehungsweise "Vor Ort" drückt. Über den Button "Als Zahlungsart festlegen" bestätigt der Benutzer das Systems, dass das die gewählte Zahlmethode vom Kunden ist.<br> 
Sind alle Daten vollständig, so muss der Admin zum Schluss noch auf den Button Buchung anlegen drücken. In diesem Moment wird die Buchung in das System hinzugefügt.<br>
<img width="337" alt="image" src="https://user-images.githubusercontent.com/128059135/236661058-d0048ab2-3d87-4b50-9c43-67cc52a51b6b.png">


### **Buchung anlegen Überweisung**<br>
Diese Seite verfügt über die gleichen Funktionen wie die Seite "Buchung anlegen Paypal". Der einzige Unterschied ist, dass hier eine Überweisung als Zahlungsmethode ausgewählt ist. Diese beinhaltet den Zahlungsempfänger, dessen IBAN und einen Verwendungszweck, der noch ausgefüllt werden muss.<br>
<img width="607" alt="image" src="https://user-images.githubusercontent.com/128059135/236661110-a756e583-b056-4210-8e07-7f0d22168fac.png">


### **Buchung anlegen vor Ort**<br>
Diese Seite verfügt über die gleichen Funktionen wie die Seite "Buchung anlegen Paypal". Der einzige Unterschied ist, dass hier als Zahlungsmethode "vor Ort"ausgewählt ist.<br>
<img width="609" alt="image" src="https://user-images.githubusercontent.com/128059135/236661123-1eab265a-bf86-483b-9ce9-c0312124398c.png">


### **Error Buchung anlegen**<br>
Diese Seite zeigt ein Beispiel, was passiert wenn man eine ungültige Buchung auf Grund von zum Beispiel ungültigen Schriftzeichen anlegen möchte. Auf dieser Seite ist zu erkennen, dass die Handynummer zwei ungültige Zeichen enthält. Drückt der User auf Buchung anlegen, gelangt er auf die Seite "Errormeldung".<br>
<img width="495" alt="image" src="https://user-images.githubusercontent.com/128059135/236661439-97f38faf-b338-4f2f-8ae3-1cb091d19f15.png">


### **Errormeldung**<br>
Diese Seite zeigt einem eine Fehlermeldung an, wenn zuvor ungültige Daten bei der Buchung eingetragen wurden. Drückt man auf den Pfeil gelangt man auf die Seite "Error Buchung anlegen Fehler Anzeige".<br>
<img width="494" alt="image" src="https://user-images.githubusercontent.com/128059135/236661452-1d27578a-b4c7-4dbd-a205-b107f3fc54bd.png">


### **Error Buchung anlegen Fehler Anzeige**<br>
Auf dieser Seite wird einem angezeigt, wo genau der Fehler gemacht wurde. Dies wird durch einen roten Unterstrich markiert. Sobald man diesen verbessert hat, kann man auf "Buchung anlegen" drücken, und die Buchung wird angelegt. Dieser Prozess ist nicht Bestandteil des UI Mockups. Andernfalls kann man als Benutzer des Systems auf den Pfeil oben rechts in der Ecke drücken und gelangt zurück auf die Seite "Buchung anlegen Überweisung".<br>
<img width="493" alt="image" src="https://user-images.githubusercontent.com/128059135/236661461-3d5c4a46-2de1-4ff5-896c-fccc9bd3d232.png">


### **Räume**<br>
Diese Seite bietet eine Übersicht über die verfügbaren Räume in dem Hotel. Wenn man auf der linken Navigationsseite auf einen Punkt drauf drückt, wird man auf die entsprechende Seite navigiert. Rechts sind alle Zimmer aufgelistet mit grundlegenden Eigenschaften, die das Hotel anbietet dargestellt. Die Funktionen, welche dem Benutzer des Systems zur Verfügung stehen sind, dass er auf das Stiftsymbol neben dem jeweiligen Raumnamen drücken kann. So wird er auf die Seite "Einzelzimmer Beschreibung" navigiert.<br>
<img width="590" alt="image" src="https://user-images.githubusercontent.com/128059135/236661479-9c4a0078-6b3d-4b87-91e6-e099efe4f7e8.png">


### **Einzelzimmer Beschreibung**<br>
Diese Seite beinhaltet alle Informationen zu dem ausgewählten Zimmer. Wenn man auf der linken Navigationsseite auf einen Punkt drauf drückt, wird man auf die entsprechende Seite navigiert. Rechts ist ein Überblick zu dem jeweiligen Zimmer. Nebenan ist ein Pfeilsymbol über welches sich die Bilder bearbeiten lassen. Dies ist nicht Bestandteil des UI Mockups. Im unteren Teil ist eine Beschreibung zu dem Zimmer, welche man ebenfalls bearbeiten kann. Über ein Klick auf den Button "speichern" gelangt man zurück auf die Seite "Einzelzimmer Beschreibung". Drückt man auf das Wort "Preise" wird man auf die Seite "Einzelzimmer Preise" navigiert. Drückt man auf das Plussymbol nebenan, kann man eine weitere Kategorie hinzufügen, zu welcher das Zimmer Informationen bereithält. Wenn man auf den Stift neben der Beschreibung drückt, kann man diese bearbeiten.<br>
<img width="442" alt="image" src="https://user-images.githubusercontent.com/128059135/236661485-59942868-277d-47bc-923d-c9b58429e718.png">


### **Einzelzimmer Preise**<br>
Diese Seite beinhaltet alle Preisinformationen zu dem ausgewählten Zimmer. Wenn man auf der linken Navigationsseite auf einen Punkt drauf drückt, wird man auf die entsprechende Seite navigiert. Rechts ist ein Überblick zu dem jeweiligen Zimmer. Nebenan ist ein Pfeilsymbol über welches sich die Bilder bearbeiten lassen. Dies ist nicht Bestandteil des UI Mockups. Im unteren Teil sind die Preise zu dem Zimmer gelistet, welche man ebenfalls bearbeiten kann. Über ein Klick auf den Button "speichern" gelangt man zurück auf die Seite "Einzelzimmer Beschreibung". Drückt man auf das Wort "Beschreibung" wird man auf die Seite "Einzelzimmer Beschreibung" navigiert. Wenn man auf den Stift neben der Preisübersicht drückt, kann man diese bearbeiten.<br>
<img width="446" alt="image" src="https://user-images.githubusercontent.com/128059135/236661495-b5d71a54-a2d8-43c3-9366-e74b28de80e4.png">


### **Räume Dashboard Besetzt**<br>
Diese Seite bietet eine Gesamtübersicht gefiltert nach Besetzten und unbesetzten Zimmern. Wenn man auf der linken Navigationsseite auf einen Punkt drauf drückt, wird man auf die entsprechende Seite navigiert. <br>
Rechts auf dem Dashboard lässt sich in dem obersten Feld ein Datum auswählen, für welches man eine Übersicht haben möchte. Drückt man auf den Pfeil neben dem ausgewählten Datum, wird ein Kalender ausgeklappt und man kann das Datum ändern. Dieser Prozess ist nicht Bestandteil des UI Mockups. Rechts nebenan ist die Vorauswahl auf besetzte Zimmer getroffen. Drückt man hier auf den Pfeil, wird man auf die Seite "Räume Dashboard Anzahl Filter" navigiert.<br>
Unten drunter befindet sich eine Übersicht über die besetzten und freien Zimmer in dem Hotel. Rechts unten sind alle Zimmer, gefiltert auf besetzt und frei, in Form eines Kreisdiagramms zusammengefasst.<br>
<img width="446" alt="image" src="https://user-images.githubusercontent.com/128059135/236661507-8dc32a14-580d-466b-9cf2-6e5817d3ee8f.png">



### **Räume Dashboard Besetzt Filter**<br>
Auf dieser Seite kann man neben dem Navigieren auf andere Seiten über die Navigationsleiste lediglich den Status auf eine Übersicht für geputzte Zimmer sich anzeigen lassen. Hierfür drückt man auf das Kästchen neben dem Wort "Geputzt" neben der Dropdownauswahl. Somit wird ein Haken gesetzt (bereits im UI Mockup geschehen) und man wird auf die Seite "Räume Dashboard Putzen" navigiert.<br>
<img width="445" alt="image" src="https://user-images.githubusercontent.com/128059135/236661542-51f5e88d-a9b8-4746-a6a0-a796595fafec.png">


### **Räume Dashboard Putzen**<br>
Diese Seite bietet eine Gesamtübersicht gefiltert nach ungeputzten und schon gereinigten Zimmern. Wenn man auf der linken Navigationsseite auf einen Punkt drauf drückt, wird man auf die entsprechende Seite navigiert. <br>
Rechts auf dem Dashboard lässt sich in dem obersten Feld ein Datum auswählen, für welches man eine Übersicht haben möchte. Drückt man auf den Pfeil neben dem ausgewählten Datum, wird ein Kalender ausgeklappt und man kann das Datum ändern. Dieser Prozess ist nicht Bestandteil des UI Mockups. Rechts nebenan ist die Auswahl auf gereinigte Zimmer getroffen. Drückt man hier auf den Pfeil, kann man über ein Dropdownmenu sich für eine Übersicht für besetzte und unbesetzte Zimmer anzeigen lassen. Dieser Prozess ist nicht Bestandteil des UI Mockups.<br>
Unten drunter befindet sich eine Übersicht über die schon gereinigten und noch nicht geputzten Zimmer in dem Hotel. Rechts unten sind alle Zimmer, gefiltert auf geputzt und und ungeputzt, in Form eines Kreisdiagramms zusammengefasst.<br>
<img width="445" alt="image" src="https://user-images.githubusercontent.com/128059135/236661531-31b1ca9c-81d0-4282-9c59-29003f14a0a1.png">


### **Gäste**<br>
Auf dieser Seite ist eine Übersicht über alle sich in dem Hotel befindlichen Gäste. Über ein Klick auf das jeweilige Wort auf der linken Navigationsleiste wird man auf die passende Seite navigiert.<br>
Rechts davon sind alle Gäste gelistet, die zur Zeit im Hotel eingecheckt sind. In der oberen linken Ecke gibt es ein Feld, über welches man nach einen Gast suchen kann. Wenn man auf dieses draufdrückt, kann man eine Gast-ID eingeben und das System zeigt einem automatisch den Gast, welchem die ID zugeordnet ist, an. Dieser Prozess ist nicht Bestandteil des UI Mockups. In der Tabelle werden neben der Gäste ID, der Vorname, Nachname, das Geburtsdatum, die Adresse, Email und eine Telefonnummer angegeben. Drückt man auf die entsprechende Gäste ID wird man auf die Seite "Gäste Details" navigiert. Es lässt sich ebenfalls nach Vornamen sowie Nachnamen, Geburtsdatum, Adresse, Email und Telefonnummer filtern. Dies kann der Administrator über ein Klick auf das Filter Symbol machen. Anschließend erscheint eine Dropdownauswahl, wo er nach einem Vor-/Nachnamen beziehungsweise Geburtsdatum, Adresse, Email und Telefonnummer filtern kann.<br>
<img width="514" alt="image" src="https://user-images.githubusercontent.com/128059135/236661561-c8bd3b71-83fd-4366-81f3-6ed5b38f7bb1.png">


### **Gäste Details**<br>
Auf dieser Seite sind alle Details zu dem ausgewählten Gast gespeichert. Diese Informationen lassen sich auf der linken Seit der Darstellung finden. Oben rechts befindet sich ein Stiftsymbol. Über dieses lassen sich die persönlichen Informationen zu dem Gast bearbeiten, im Falle, dass er zum Beispiel eine neue Handynummer hat.Dieser Prozess ist nicht Bestandteil des UI Mockups. Rechts neben den Kontaktdetails befindet sich eine Übersicht welche Buchungen der Gast bereits vorgenommen hat. Drückt man auf eine diese drauf, gelangt man auf die Seite "Buchungsverlauf". Über den Button "Zurück" in der unteren rechten Ecke gelangt man auf die Seite "Gäste".<br>
<img width="590" alt="image" src="https://user-images.githubusercontent.com/128059135/236661795-8d4ce569-8e9f-47d6-85b0-8d4db0ef165c.png">


### **Buchungsverlauf**<br>
Diese Seite zeigt eine Übersicht über eine schon von dem zuvor ausgewählten Kunden erstellte Buchung. Alle Informationen zu dieser Buchung sind hier abgebildet. Über den Button unten rechts in der Ecke "Zurück", gelangt man auf die Seite "Gäste Details".<br>
<img width="591" alt="image" src="https://user-images.githubusercontent.com/128059135/236661805-9ae1787e-3882-4e5e-a131-05c72d761140.png">


### **Putzkalender**<br>
Auf dieser Seite ist der Putzkalender für das Hotel zu finden. Über ein Klick auf das jeweilige Wort auf der linken Navigationsleiste wird man auf die passende Seite navigiert.<br>
Rechts davon befindet sich ein Kalender in Monatsansicht. Über den Button "April" beziehungsweise "2023" lässt sich durch ein Klick kauf das jeweilige Feld ein neuer Monat beziehungsweise Jahr auswählen. Hierfür erscheint ein Dropdownmenu, bei welchem man auf einen Monat beziehungsweise ein Jahr filtern kann. Dieser Prozess ist nicht Bestandteil des UI Mockups. Rechts davon lässt sich auf Wochenansicht und Tagesansicht wechseln, indem man auf das entsprechende Wort drauf drückt. Dieser Prozess beziehungsweise die anderen beiden Darstellungen sind nicht im UI Mockup dargestellt. Oben rechts in der Ecke gibt es einen Button "Hinzufügen" und die Möglichkeit nach einer BuchungsID zu suchen. Wenn man auf ein Datum drauf drückt gelangt man auf die Seite "Putzkalender Tag".<br>
<img width="671" alt="image" src="https://user-images.githubusercontent.com/128059135/236661810-e317ba4b-e160-41ec-86e5-68b19b4be389.png">


### **Putzkalender Tag**<br>
Auf dieser Seite erhält man für den ausgewählten Tag eine Übersicht welche Zimmer schon gereinigt wurden und welche noch nicht. Über das oben angezeigte Datum, lässt sich auch ein anderes auswählen, in dem der Benutzer des Systems auf die Pfeile neben den Angaben drückt und einen anderen Tag, Monat und Jahr auswählt. <br>
Links auf der Tabelle wird einem die Raumnummer angezeigt. Nebendran der Raumtyp, die Putzart, den Verantwortlichen, den Status und die Uhrzeit. An den grau ausgefüllten Filtersymbolen lässt sich erkennen, dass in dieser Spalte bereits ein Filter gesetzt wurde. Der Status zeigt an, ob ein Zimmer schon gereinigt wurde oder noch nicht. Dieser ist abhängig davon, ob die Putzkraft über ihre App (unten beschrieben) schon eingecheckt hat, oder noch nicht. Offen bedeutet, dass die Putzkraft noch nicht anwesend war. Besetzt bedeutet, dass sie gerade das Zimmer reinigt. Die Uhrzeit rechts zeigt an, wann die Reinigungskraft eingecheckt beziehungsweise wieder ausgecheckt hat. Möchte der Administrator des Systems nach zusätzlichen Kriterien Filtern, so muss er auf das Filter Symbol drücken. Drückt er beispielsweise auf das Symbol neben dem Wort "Raumnummer" gelangt er auf die Seite "Putzkalender Tag Filter".
Drückt man auf einen Raum, wird man auf die Seite "Putzkalender Details" navigiert.<br>
<img width="672" alt="image" src="https://user-images.githubusercontent.com/128059135/236661820-aadf1fc9-4bca-46cd-ab55-6cdaf732b4ff.png">


### **Putzkalender Tag Filter**<br>
Auf dieser Seite kann der Benutzer des Systems einen Filter hinzufügen. In diesem Fall kann er auf einen ausgewählten Raum filtern. Dies macht er durch ein Klick auf den jeweiligen Raum. In diesem Moment wird ein Haken neben dem ausgewählten Raum gesetzt und er wird automatisch auf die Seite "Putzkalender Tag Filter Raum 4" navigiert. Weiter hat der Benutzer die Möglichkeit über den Scroll Regler sich weitere Räume auszuwählen, die noch nicht auf dieser Auswahlseite zu sehen sind.<br>
<img width="671" alt="image" src="https://user-images.githubusercontent.com/128059135/236661839-f3a2d84c-32af-4a7b-8790-15e46509011b.png">


### **Putzkalender Tag Filter Raum 4**<br>
Auf dieser Seite erhält man als Benutzer des Systems einen nach Raumnummer gefilterten Putzstatus. Über das Filtersymbol kann der Benutzer alle Filter wieder löschen. Hierfür muss er bestehende Filter wieder entfernen. Dieser Prozess ist nicht Bestandteil des UI Mockups. Möchte der User sich die Details zum Reinigungsstaus des Zimmers anschauen, so kann er auf den gefilterten Raum drücken. So gelangt er auf die Seite "Putzkalender Details".<br>
<img width="670" alt="image" src="https://user-images.githubusercontent.com/128059135/236661848-e85238bb-0774-48f5-bcd2-3f556139e15d.png">



### **Putzkalender Details**<br>
Auf dieser Seite erhält der User alle Reinigungsinformationen zu dem ausgewählten Raum. Oben steht neben der Raumnummer der Verantwortliche, um welchen Zimmertyp es sich handelt und welche Reinigung anfällt. Über den Button zurück gelangt der User zurück auf die Seite von welcher er auf diese hier gestoßen ist. Beispielhaft landet er so auf die Seite "Putzkalender Tag Filter Raum 4".<br>
Unten drunter befindet sich eine Beschreibung zu der anfallenden Reinigung. Unterhalb dessen sind alle To dos gelistet, die die Reinigungskraft bei anfallender Reinigung zu erledigen hat. Drückt der Administrator auf den Button "Speichern", gelangt er zurück auf die Seite von welcher er auf diese hier gestoßen ist. Beispielhaft landet er so auf die Seite "Putzkalender Tag Filter Raum 4".<br>
Auch hat der Benutzer des Systems die Möglichkeit auf den Button "Erledigt" zu drücken, wenn die Reinigung abgeschlossen ist und die Putzkraft nicht mit ihrem Handy ausgecheckt hat, sodass es automatisch in dem System gespeichert wird, sondern an der Rezeption Bescheid gegeben hat. In diesem Fall wird man als Benutzer auf die Seite "Putzkalender Tag Filter Erledigt" weitergeleitet.<br>
<img width="667" alt="image" src="https://user-images.githubusercontent.com/128059135/236661857-ea045e74-7c41-473c-b898-69a23e41e9a5.png">


### **Putzkalender Tag Filter Erledigt**<br>
Diese Seite zeigt das gleiche an wie die Seite "Putzkalender Tag Filter Raum 4". Der Unterschied zu dieser ist allerdings, dass nun die Reinigung in dem Raum abgeschlossen ist und die Uhrzeit des Auscheckens der Putzkraft ist dem entsprechenden Feld vermerkt. Möchte der Benutzer des Systems sich Details zum erledigten Putzen des Raums ansehen, so kann er auf die entsprechende Raumnummer drücken und wird so auf die Seite "Putzkalender Details" navigiert. Möchte er zurück zur Startansicht des Putzkalenders, so kann er das mittels einem Klick auf "Putzkalender" auf der linken Navigationsleiste tun.<br>
<img width="670" alt="image" src="https://user-images.githubusercontent.com/128059135/236661864-8a41d0eb-51a6-47cb-b35f-fea93e822962.png">


### **Einstellungen**<br>
Auf dieser Seite wird einem der angemeldete Benutzer des Systems angezeigt. Zu diesem werden alle systemrelevanten Daten hier abgebildet. Möchte dieser jene bearbeiten, kann er dies über ein Klick auf das Stift Symbol oben rechts in der Ecke tun. So gelangt er auf die Seite "Einstellungen bearbeiten". Auf der linken Navigationsleiste kann der Benutzer durch einen Klick auf das entsprechende Wort auf die jeweilige Seite wechseln.<br>
<img width="511" alt="image" src="https://user-images.githubusercontent.com/128059135/236661880-7c63bf96-a0e4-431b-a9f1-294d2e253f95.png">


### **Einstellungen bearbeiten**<br>
Auf dieser Seite kann der Benutzer des Systems seine Daten ändern indem er in das jeweilige Feld drückt und die Daten ändert beziehungsweise auf die Pfeile drückt und eine andere Rolle, Sprache beziehungsweise Zeitzone auswählt. Auswahlfelder stellen Dropdownmenüs dar. Dieser Prozess ist nicht Bestandteil des UI Mockups. Hat der Benutzer alle Felder, die er ändern möchte, aktualisiert, so kann er auf das Feld "Speichern" drücken und gelangt so zurück auf die Seite "Einstellungen". Hat er sich dazu entschieden doch nichts zu bearbeiten, wird er durch einen Klick auf "Zurück" auch zurück auf die Seite "Einstellung" navigiert.<br>
<img width="508" alt="image" src="https://user-images.githubusercontent.com/128059135/236661890-b035fba3-bf15-49d0-8e07-6151e36638b4.png">


### **Mitarbeiter**<br>
Auf dieser Seite werden alle Mitarbeiter des Hotels angezeigt. Über ein Klick auf das jeweilige Wort auf der linken Navigationsleiste wird man auf die passende Seite navigiert.<br>
Rechts davon sind die Mitarbeiter geordnet nach ihrer Personalnummer gelistet. Über eine Eingabe in das Feld "Suche nach Personalnummer" lässt sich eine Person über ihre Personalnummer suchen. Ist die Personalnummer ungültig, erscheint eine Fehlermeldung und der Benutzer wird erneut aufgefordert nach einer Personalnummer zu suchen.Dieser Prozess ist nicht Bestandteil des UI Mockups. Oben rechts in der Ecke kann man einen neuen Mitarbeiter hinzufügen, in dem man auf den Button "Hinzufügen" drückt. Über die Filtersymbole lässt es sich nach bestimmten Eigenschaften filtern. Dieser Prozess ist nicht Bestandteil des UI Mockups.Wählt der Benutzer des Systems einen Mitarbeiter aus, so wird er auf die Seite "Mitarbeiter Details aktiv" geleitet.<br>
<img width="970" alt="image" src="https://user-images.githubusercontent.com/128059135/236661917-213bea9c-4b66-471d-99d1-794bb2a91933.png">


### **Mitarbeiter Details aktiv**<br>
Auf dieser Seite sind detaillierte Informationen zu dem ausgewählten Mitarbeiter zu finden. Dies lassen sich über den Pfeil oben rechts bearbeiten. Diese damit verbundenen Schritte sind nicht Bestandteil des UI Mockups. Drückt der Benutzer auf jenen Pfeil, so wird er auf eine Seite geleitet, auf welcher sich alle Daten ändern lassen. Über den Button "Speichern" wird er zurück auf diese Seite "Mitarbeiter" geleitet. Ebenfalls, wenn er auf den Button "Zurück" drückt, gelangt er auf die Seite "Mitarbeiter". Möchte der Benutzer den Mitarbeiter als passiven Benutzer des Systems festlegen, so kann er das über den grünen Schieberegler neben dem Wort "active user" tun. In diesem Moment wird er auf die Seite "Mitarbeiter Details Inaktiv" geleitet.<br>
<img width="474" alt="image" src="https://user-images.githubusercontent.com/128059135/236661931-304c9d02-d6f9-422d-ad94-3eac8cbb7b5b.png">


### **Mitarbeiter Details Inaktiv**<br>
Diese Seite beinhaltet die gleichen Funktionen wie die Seite "Mitarbeiter Details aktiv". Der Unterschied zu dieser ist, dass nun der ausgewählte Mitarbeiter als inaktiver Benutzer angezeigt wird. Was sich an dem grauen Schieberegler erkennen lässt. Drückt man nun auf "Speichern", gelangt der Benutzer auf die Seite "Mitarbeiter inaktiv".<br>
<img width="477" alt="image" src="https://user-images.githubusercontent.com/128059135/236661939-5d833b85-29b7-4cd2-b448-45c01e21610a.png">


### **Mitarbeiter Inaktiv**<br>
Diese Seite beinhaltet die gleichen Funktionen wie die Seite "Mitarbeiter". Der einzige Unterschied ist, dass nun der so eben als inaktiv bestimmte Mitarbeiter ausgegraut ist.<br>
<img width="476" alt="image" src="https://user-images.githubusercontent.com/128059135/236661946-85f9f566-1928-43ed-a351-910661ea6a84.png">


***
## UI für das Hotel -- App für die Putzkraft
Im folgenden werden die Funktionen der App beschrieben, die der Putzkraft zur Verfügung steht, wenn sie einen Raum reinigt.

### **App Login**<br>
Diese Seite ist die Startseite für die Putzkraft, auf welcher sie sich vor jeder Putzschicht anmelden muss.
In das obere Feld muss die Putzkraft seinen Benutzernamen für das System eintragen und in das untere Feld das dazugehörige Passwort. Anschließend kann er auf den Button "Login" drücken und gelangt so auf die Seite "Scan in". Wenn er sein Passwort vergessen hat, hat er die Möglichkeit auf den Schriftzug "Passwort vergessen" zu drücken. Dann gelangt er auf die Seite "Passwort vergessen App".<br>
<img width="147" alt="image" src="https://user-images.githubusercontent.com/128059135/236661961-a78b2cff-4ce2-45f2-bf8c-c089c1be9ebc.png">


### **Passwort vergessen App**<br>
Auf diese Seite stößt die Putzkraft, wenn sie auf der Seite "App Login" auf den Schriftzug "Passwort vergessen" gedrückt hat. <br>
Auf dieser Seite hat sie dann zwei Felder auszufüllen. Zum einen den Mädchennamen ihrer Mutter und zum anderen ihre Emailadresse. Wenn sie beide Felder ausgefüllt hat, kann sie auf den Button "Zurücksetzen" drücken. In diesem Moment bekommt sie auf ihre angegebene Emailadresse einen Link, über welchen sie ihr Passwort zurücksetzen kann. Dieser Prozess ist nicht Bestandteil des UI Mockups. Wenn man auf den Button "Zurücksetzen" drückt, gelangt man ebenfalls auf die Seite "App Login" zurück. Unten links auf der Seite befindet sich ein Pfeilsymbol. Wenn man dieses drückt, wird man ebenfalls zurück auf die Seite "App Login" navigiert.<br>
<img width="152" alt="image" src="https://user-images.githubusercontent.com/128059135/236661990-5281f241-1739-44fa-8449-f98c06e409be.png">


### **Scan In**<br>
Dieser Screen erscheint sobald die Putzkraft sich erfolgreich angemeldet hat. Diese Ansicht zeigt die Perspektive, wenn die Putzkraft ihr Handy an den QR Code neben dem entsprechenden Zimmer hält. Dies bedeutet, dass die Kamera von ihrem Handy automatisch angeht und sie ihr Handy nur noch an den QR Code halten muss. Sobald dieser gescannt wurde, gelangt sie auf die Seite "Übersicht In". Über den Button "logout" in der linken unteren Ecke, kann die Reinigungskraft sich wieder von der App abmelden.<br>
<img width="148" alt="image" src="https://user-images.githubusercontent.com/128059135/236661970-d93a68a8-e240-4f0b-9295-6d81adc81413.png">

### **Übersicht In**<br>
Auf dieser Übersicht sieht die Putzkraft, dass sie in dem Raum eingecheckt hat. Das Datum und die Uhrzeit des Eincheckens werden auf dieser Seite angezeigt. Ebenfalls sieht die Putzkraft in welchem Raum sie sich befindet. Drückt sie auf den Button "Check out" wir sie auf die Seite "Scan Out" geleitet. Über den Button "logout" in der linken unteren Ecke, kann die Reinigungskraft sich wieder von der App abmelden.<br>
<img width="146" alt="image" src="https://user-images.githubusercontent.com/128059135/236662008-3b7ca28f-a531-4347-bdeb-e517997ca9b9.png">


### **Scan Out**<br>
Dieser Screen erscheint sobald die Putzkraft aus dem Zimmer auschecken möchte. Diese Ansicht zeigt die Perspektive, wenn die Putzkraft ihr Handy an den QR Code neben dem entsprechenden Zimmer hält. Dies bedeutet, dass die Kamera von ihrem Handy automatisch angeht und sie ihr Handy nur noch an den QR Code halten muss. Sobald dieser gescannt wurde, gelangt sie auf die Seite "Übersicht Out". Über den Button "logout" in der linken unteren Ecke, kann die Reinigungskraft sich wieder von der App abmelden.<br>
<img width="146" alt="image" src="https://user-images.githubusercontent.com/128059135/236662020-7e98dc86-7310-41ba-ad29-a9a92c121ba9.png">


### **Übersicht Out**<br>
Auf dieser Übersicht sieht die Putzkraft, dass sie erfolgreich aus dem Raum ausgecheckt hat. Das Datum und die Uhrzeit des Auschecken werden auf dieser Seite angezeigt. Ebenfalls sieht die Putzkraft in welchem Raum sie gereinigt hat. Drückt sie auf den Button "Check in" wir sie auf die Seite "Scan In" geleitet. Dies kann sie tun, sobald sie in einen neuen Raum einchecken möchte, um diesen zu reinigen. Über den Button "logout" in der linken unteren Ecke, kann die Reinigungskraft sich wieder von der App abmelden.<br>
<img width="150" alt="image" src="https://user-images.githubusercontent.com/128059135/236662033-0578f6c9-a6a6-4a06-b199-8a7862375e50.png">





***
## Zukünftige Versionen
In zukünftigen Versionen werden Bezahlmethoden in das System integriert werden. Weiter werden variable Preise für die jeweiligen Zimmer je nach Saison eingeführt werden, so dass beispielsweise in Wintermonaten der Zimmerpreis geringer ist als im Sommer. Aber auch, dass für die Gäste je nach Alter in einem Zimmer ein unterschiedlicher Preis anfällt.
Bei einer Erweiterung des Systems werden noch weitere Pakete, wie Angebote für das Fitnessstudio oder dem Wellnessbereich des Hotels,  hinzukommen, die man als Gast zusätzlich buchen kann sowie die Möglichkeit Parkplätze auf dem sich vor dem Hotel befindlichen Parkplatz im Voraus zu reservieren.<br>
Weiter wird die Homepage in späteren Versionen veröffentlicht werden, so dass Kunden in Zukunft Buchungen nicht nur per Telefon oder vor Ort sondern auch über die Website vornehmen können.<br>
Zusätzlich wird ein HR System in die Software integriert werden. Über dieses haben die Admins der Software dann die Möglichkeit genauere Informationen zu ihren Mitarbeitern zu sehen, wie zum Beispiel ein Überblick darüber zu bekommen, wann ihre Mitarbeiter im Urlaub sind.

