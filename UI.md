## Regeln

### Textfelder

- Zu langer Text
: Wenn der Text zu lang ist, wird weitere Eingabe ignoriert
- Kein gültiger Character (siehe [Chartable](https://github.com/AnimeJunkies-TV/ARF-Editor/wiki/Resourcen#chartable))
: Wenn ein ungültiges Zeichen eingegeben wurde, wird dieses ignoriert

### Auswahlmenüs

- Nichts ausgewählt
: Wenn nichts richtig ausgewählt wurde, wird beim Verlassen des Felds automatisch das erste Element in der Auswahlliste ausgewählt

### Zahlenfelder

- Zahl zu hoch oder zu niedrig
: Wenn eine Zahl zu hoch oder zu niedrig ist, wird es automatisch zum Maximum/Minimum gesetzt

## Menu

![ARF-Editor Menu Screenshot](https://github.com/AnimeJunkies-TV/ARF-Editor/blob/master/screenshots/menu/menu.png?raw=True)

-	<details>
	<summary>Datei</summary>
        <br />
        <img src="https://github.com/AnimeJunkies-TV/ARF-Editor/blob/master/screenshots/menu/datei/datei.png?raw=True"/>

	-	<details>
		<summary>Neu</summary>
                <br />
                <img src="https://github.com/AnimeJunkies-TV/ARF-Editor/blob/master/screenshots/menu/datei/neu.png?raw=True"/>

		- `Karte`
		: Erstellt eine neue Karte
		- `Attacke`
		: Erstellt eine neue Attacke

		</details>

	- `öffnen`
	: Öffnet eine Datei und den dazugehörigen Editor

	- `Speichern`
	: Überschreibt die aktuell geöffnete Datei wenn eine geöffnet wurde, ansonsten wird der _speichern unter_ Dialog angezeigt

	- `Speichern unter`
	: Speichert die aktuelle Daten in einer neuen Datei


	</details>
-	<details>
	<summary>Tools</summary>
        <br />
        <img src="https://github.com/AnimeJunkies-TV/ARF-Editor/blob/master/screenshots/menu/tools/tools.png?raw=True"/>

	- `In Datenbank eintragen`
	: Speichert die aktuellen Daten in der Datenbank (sollte nicht notwendig sein zu nutzen)

	- `Prüfen`
	: Sieht je nach Editor anders aus. Hiermit können die aktuellen Daten auf Gültigkeit überprüft werden

	-	<details>
		<summary>Fenster</summary>
                <br />
                <img src="https://github.com/AnimeJunkies-TV/ARF-Editor/blob/master/screenshots/menu/tools/fenster/wechseln_2.png?raw=True"/>
                <img src="https://github.com/AnimeJunkies-TV/ARF-Editor/blob/master/screenshots/menu/tools/fenster/wechseln.png?raw=True"/>
                
			
	    - `Wechseln`: `ARC-Editor`
	    : Wechselt zum Karteneditor
	    - `Wechseln`: `ARA-Editor`
	    : Wechselt zum Attackeneditor

		</details>

	</details>

-   <details>
    <summary>Optionen</summary>
    <br />
    <img src="https://github.com/AnimeJunkies-TV/ARF-Editor/blob/master/screenshots/menu/optionen/optionen.png?raw=True"/>
    <br />

    - `Datenbankpfad auswählen`
    : Setzt den Pfad zur Datenbank für Vervollständigung von Attacken und Karten

    - `Informationen`
    : Zeigt Informationen zum Editor an

    </details>

</details>

## ARC-Editor

### Allgemein

![ARC-Editor Allgemein Screenshot](https://github.com/AnimeJunkies-TV/ARF-Editor/blob/master/screenshots/arc/allgemein.png?raw=True)

> Hier sind allgemeine Informationen über die Karte

- `ID`
: Die ID von der Karte

- `Name`
: Der Name von der Karte

- `Beschreibung`
: Eine kurze Beschreibung von der Karte

- `Herkunft`
: Der Anime aus der die Karte stammt

- `Seltenheit`
: Wie selten die Karte ist

- `Geschlecht`
: Das Geschlecht der Karte

- `Boost mit Karten`
: Fünf Karten, bei denen diese Karte im Kampf einen Statuswertboost bekommt


### Stats

![ARC-Editor Stats Screenshot](https://github.com/AnimeJunkies-TV/ARF-Editor/blob/master/screenshots/arc/stats.png?raw=True)

> Hier sind alle Statuswerte der Karte

- `Level`
: Das Level der Karte wenn man diese erhält

- `Statuswerte`
: Dieses Feld zeigt die Summe der Statuswerte an, wenn dieses Feld überschritten wird, sind die Werte ungültig

- `Angriff`
: Wie stark die Angriffe der Karte sein sollen

- `Verteidigung`
: Wie stark der gegnerische Schaden verringert werden soll

- `Schnelligkeit`
: Dieser Wert gibt an welche Karte zuerst ran kommt, außerdem wird bei höherer Schnelligkeit die Chance auf einen Volltreffer verringert

- `Lebenspunkte`
: Wieviele Lebenspunkte die Karte hat

- `Attacken`
: 4 Attacken die die Karte standartmäßig für den Kampf besitzt

- `Erlernbare Attacken`
: 30 Attacken die per Levelaufstieg erlernt werden können, `Erlernbare Attacke` ist die Attacke die erlernt werden kann und `Level` das Level das erreicht werden muss um diese Attacke zu erlernen

### Attacken erlernbar per Item

![ARC-Editor erlernbare Attacken per Items Screenshot](https://github.com/AnimeJunkies-TV/ARF-Editor/blob/master/screenshots/arc/aepi.png?raw=True)

Eine Liste von Attacken, die durch andere Wege wie Levelaufstieg erlernt werden können

## ARA-Editor

![ARA-Editor Screenshot](https://github.com/AnimeJunkies-TV/ARF-Editor/blob/master/screenshots/ara/ara.png?raw=True)

- `ID`
: Die ID von der Attacke

- `Name`
: Der Name der Attacke

- `Anzeigetext`
: Der Text der Angezeigt wird wenn die Attacke ausgeführt wird. Siehe [Formatierung](https://github.com/AnimeJunkies-TV/ARF-Editor/wiki/Resourcen#atf)

- `Typ`
: Der Typ der Attacke
    - `Angriff`
    : Die Attacke macht Schaden

    - `Verteidigung`
    : Die Attacke verringert Schaden

    - `Heilung`
    : Die Attacke heilt Schaden

    - `Boost`
    : Die Attacke boostet Statuswerte einer eigenen Karte

    - `Statusänderung`
    : Die Attacke gibt einer gegnerischen Karte einen schlechten Effekt

- `Stärke`
: Wie stark die Attacke ist

- `Fläche`
: Wieviele Gegner die Attacke trifft.
> Bei 2 Gegnern wird das ausgewählte Ziel und ein Zufälliges der restlichen zwei Karten getroffen, bei 3 werden alle gegnerischen Karten getroffen

- [x] `Statusänderung bei Attacke`
: Wenn dieses Feld ausgewählt wird, macht die Attacke zusätlich einen Effekt

- `Status`
: Der Effekt der das Ziel erhält

- `Chance`
: Wie die Chance steht das dieser Effekt eintritt (1 zu dem Wert)

- `Beschreibung`
: Die Beschreibung von der Attacke