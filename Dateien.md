ARF steht für AnimeRoyale-File und beschreibt alle Dateientypen für AnimeRoyale


## Header

Der Headerblock ist geteilt in `0x00` : `0x0D`

Das Header ist hauptsächlich immer das selbe für alle ARF-Dateien:
```
00 01 02 03 04 05 06 07 08 09 0A     0B      0C
2B 52 4D 51 49 3C 53 5D 45 50 49 {Headertyp} FF
```
wo `0x0B` (Headertyp) den Dateitypen beschreibt

**Dateitypen**
- `0x0F`: Karte
- `0x1F`: Attacke

Genau wie das Header lassen sich ARF-Dateien in verschiedene Blöcke teilen, die sich je nach ARF-Typ unterscheiden


Notiz
> Strings sind encodiert, für die Charactertabelle siehe [hier](#chartable)

## ARC

ARC (AnimeRoyale-Card) ist ein Dateiformat für eine AnimeRoyale Karte.
In dieser sind alle Informationen über die Karte gespeichert

<details>
<summary>Adressen</summary>

Hier ist die Liste von Adressen in der Karte

> Die Adressen sind alle relativ zum Block, das heißt 0x00 würde das 0te byte vom unterteilten Block sein


### Kartendetails

Allgemeine Daten über die Karte

`0x0D` : `0x160`

|		Inhalt		|		Adresse		|		 Typ		|							Beschreibung						|
|-------------------|-------------------|-------------------|---------------------------------------------------------------|
|ID					|`0x000`  :  `0x002`|ushort				|Die ID von der Karte											|
|Name				|`0x002`  :  `0x022`|string				|Der Name der Karte												|
|Beschreibung		|`0x022`  :  `0x122`|string				|Beschreibung der Karte											|
|Herkunft			|`0x122`  :  `0x142`|string				|Der Name vom Anime												|
|Zusammenspiel		|`0x142`  :  `0x14C`|ushort[5]			|Fünf IDs bei denen die Karte einen Boost im Kampf bekommt		|
|Seltenheit			|`0x14C`  :  `0x14D`|byte				|Die [Seltenheit](#seltenheit)                                  |
|Geschlecht         |`0x14D`  :  `0x14E`|byte               |Das [Geschlecht](#geschlecht)                                  |
|Elemente           |`0x14E`  :  `0x151`|byte[2]            |Die zwei [Elemente](#elemente)                                 |
|Checksum			|`0x151`  :  `0x153`|byte[2]			|Checksum zum Prüfen des Blockes								|


`0x160` : `0x162`
```
FF FF
```


### Kartenstats

Statuswerte der Karte

`0x162` : `0x16A`

|		Inhalt		|		Adresse		|		 Typ		|							Beschreibung						|
|-------------------|-------------------|-------------------|---------------------------------------------------------------|
|Level              |`0x00`   :   `0x01`|byte               |Für welches Level der Karte diese Statuswerte gelten           |
|Angriff            |`0x01`   :   `0x02`|byte               |Wie stark die Angriffe der Karte sind                          |
|Verteidigung       |`0x02`   :   `0x03`|byte               |Wie stark der erlittene Schaden verringert wird                |
|Schnelligkeit      |`0x03`   :   `0x04`|byte               |Der Wert bestimmt wer im Kampf anfängt                         |
|LP                 |`0x04`   :   `0x06`|ushort             |Die Anzahl der Lebenspunkte                                    |
|Checksum           |`0x06`   :   `0x08`|byte[2]            |Checksum zum prüfen des Blocks                                 |


`0x16A` : `0x16C`
```
FF FF
```

### Kartenattacken

Alle Attackensachen der Karte

`0x16C` : `0x176`

> Der Attackenblock wird nochmal in 3 verschiedene Blöche unterteilt

#### Attacken

Die Attacken die die Karte im Kampf besitzt

`0x16A` : `0x174`

|		Inhalt		|		Adresse		|		 Typ		|							Beschreibung						|
|-------------------|-------------------|-------------------|---------------------------------------------------------------|
|1. Attacken ID     |`0x00`   :   `0x02`|ushort             |Die ID von der ersten Attacke                                  |
|2. Attacken ID     |`0x02`   :   `0x04`|ushort             |Die ID von der zweiten Attacke                                 |
|3. Attacken ID     |`0x04`   :   `0x06`|ushort             |Die ID von der dritten Attacke                                 |
|4. Attacken ID     |`0x06`   :   `0x08`|ushort             |Die ID von der vierten Attacke                                 |
|Checksum           |`0x08`   :   `0x0A`|byte[2]            |Checksum zum prüfen vom Block                                  |


`0x174` : `0x177`
```
FF FF FF
```

#### Erlernbare Attacken

Erlernbare Attacken sind in zwei Blocke aufgeteilt:
- `0x177` : `0x1D1`
> 30 Attacken die durch Levelaufstieg erlernt werden können
- `0x1D1` : `0x235`
> 100 Attacken die durch andere Wege wie Items oder so erlernt werden können

Das Format ist gleich, der gesamte Block ist unterteilt in 130 mal [`byte`: Level, `byte, byte` (ushort) Attacken ID].
Das heißt, wenn die ersten 3 bytes des Blocks beispielsweise `05 00 02` wären, würde das heißen das bei Level 5 die Attacke mit der ID 2 erlernt werden könnte


</details>

## ARA

ARA (AnimeRoyale-Attack) ist ein Dateiformat für eine AnimeRoyale Attacke.
Hier sind Informationen über die Attacke gespeichert


<details>
<summary>Adressen</summary>

Hier ist die Liste von Adressen in der Karte

> Die Adressen sind alle relativ zum Block, das heißt 0x00 würde das 0te byte vom unterteilten Block sein

### Body

Die Attacke ist nur in zwei Blöcke geteilt, das Header und der Body

`0x0D` : `0x135`

|		Inhalt		|		Adresse		|		 Typ		|							Beschreibung						|
|-------------------|-------------------|-------------------|---------------------------------------------------------------|
|ID                 |`0x000`  :  `0x002`|ushort             |Die ID der Attacke                                             |
|Name               |`0x002`  :  `0x022`|string             |Der Name der Karte                                             |
|AnzeigeText        |`0x022`  :  `0x122`|string             |[Text](#atf) der angezeigt wird, wenn die Attacke benutzt wird |
|Typ                |`0x122`  :  `0x123`|byte               |Der [Typ](#attackentyp) der Attacke                            |
|Range				|`0x123`  :  `0x124`|byte				|Wieviele Gegner die Attacke treffen kann						|
|Effekt             |`0x124`  :  `0x125`|byte               |Der [Effekttyp](#effekttyp) von der Attacke                    |
|Effekt Stärke		|`0x125`  :  `0x126`|byte				|Wie stark der Effekt wirkt										|
|Chance             |`0x127`  :  `0x128`|byte               |Mit welcher Chance dieser Effekt eintritt                      |
|Stärke             |`0x128`  :  `0x129`|byte               |Wie stark die Attacke ist										|
|Beschreibung		|`0x128`  :  `0x228`|string				|Die Beschreibung über die Attacke								|
|Element            |`0x228`  :  `0x229`|byte               |Das [Element](#element) der Attacke                            |
|Checksum           |`0x229`  :  `0x22B`|byte[2]            |Checksum zum prüfen vom Block									|

</details>



# Resourcen

<h2 id="element">Elemente</h2>

- `0x00`: Feuer
- `0x01`: Wasser
- `0x02`: Blitz
- `0x03`: Wind
- `0x04`: Eis
- `0x05`: Pflanze
- `0x06`: Erde
- `0x07`: Gift
- `0x08`: Medizin

<h2 id="geschlecht">Geschlechter</h2>

- `0x00`: Männlich
- `0x01`: Weiblich
- `0x02`: Divers
- `0x03`: Unbekannt

<h2 id="seltenheit">Seltenheiten</h2>

- `0x00`: Gewöhnlich
- `0x01`: Ungewöhnlich
- `0x02`: Selten
- `0x03`: Episch
- `0x04`: Legender
- `0x05`: Mystisch

<h2 id="attackentyp">Attacken-Typen</h2>

- `0x00`: Angriff
- `0x01`: Verteidigung
- `0x02`: Heilung
- `0x03`: Boost
- `0x04`: Effekt

<h2 id="effekttyp">Effekt-Typen</h2>

- `0x00`: Keiner
- `0x01`: Verbrennung
- `0x02`: Vergiftung
- `0x03`: Paralyse
- `0x04`: Verwirrung
- `0x05`: Angriffswert verniedrigen
- `0x06`: Verteidigungswert verniedrigen
- `0x07`: Angriffswert und Verteidigungswert verniedrigen
- `0x08`: Schnelligkeitswert verniedrigen
- `0x09`: Angriffswert und Schnelligkeitswert verniedrigen
- `0x0A`: Angriffswert, Verteidigungswert, Schnelligkeitswert verniedrigen
- `0x0B`: Verteidigungswert, Schnelligkeitswert verniedrigen
- `0x0C`: Angriffswert erhöhen
- `0x0D`: Verteidigungswert erhöhen
- `0x0E`: Angriffswert, Verteidigungswert erhöhen
- `0x0F`: Schnelligkeitswert erhöhen
- `0x10`: Angriffswert und Schnelligkeitswert erhöhen
- `0x11`: Angriffswert, Verteidigungswert, Schnelligkeitswert erhöhen
- `0x12`: Verteidigungswert, Schnelligkeitswert erhöhen