# Sprint 1
### Ziele für diesen Sprint:
* Skill öffnen
* Spieleranzahl einstellen
* Usernamen einstellen
* Level einstellen
* Kategorie einstellen
* Grundzüge des Modells implementieren

### Wie funktioniert der Skill?
* Alexa, öffne Braingain! - Alexa öffnet den Skill und gibt eine Antwort aus
* Wir sind 2 Spieler! - Alexa speichert '2' als Anzahl der Spieler und fragt nach den Spielernamen
* Ich bin Joseph! - Alexa speichert den Namen 'Joseph' für Spieler 1 ab und gibt den Namen zur Bestätigung nochmals aus
* Ich bin Maria! - Alexa speichert den Namen 'Maria' für Spieler 2 ab und gibt den Namen zur Bestätigung aus
* Wir spielen einfach! - Alexa speichert 'einfach' als Level ab und gibt das Level zur Bestätigung aus
* Wir wollen Mathe spielen! - Alexa speichert 'Mathe' als Kategorie ab und gibt die Kategorie zur Bestätigung aus
* .. - Die Daten, welche die SkillHandler sammeln, werden an das Modell weitergegeben und verarbeitet.

### Grenzen:
* Die Spieleranzahl ist auf mindestens 1 und maximal 4 Spieler begrenzt.
* Die Levelbezeichnungen sind 'einfach', 'mittel', 'schwer', 'anspruchsvoll'
* Die Kategorien sind 'Mathe', 'Logik', 'Geographie', 'Gehirntraining'
* Wegen einigen nun behobenen Fehlern können nur erstmal nur bestimmte Namen eingegeben werden. Diese sind 'Anna', 'Magdalena', 'Maria', 'Joseph', 'Max', 'Sepp' und 'Lisa'

### UML Diagramm:
#### [Sequenzdiagramm](https://github.com/sweIhm-ws2018-19/skillproject-di-6/blob/master/Gehirnjogging/1.Sprint/Sequenzdiagramm%20Sprint%201.png)
![Sequnezdiagramm, unter Gehirnjogging/1.Sprint/ zu finden](https://github.com/sweIhm-ws2018-19/skillproject-di-6/blob/master/Gehirnjogging/1.Sprint/Sequenzdiagramm%20Sprint%201.png)

### Aufgetretene Fehler:
* Im Kategorie und Level Handler sind NullPointerExceptions aufgetreten. Dies konnte durch eine Änderung des statischen Objects behoben werden.
* Bei der Compilierung des Mavenprojekts wurde das package org.junit für unsere JUnit Tests nicht gefunden. Dieses Problem konnte mit einer Änderung des pom.xml behoben werden, in dem die JUnit Version in [] geschrieben und damit erzwungen wurde.
* Beim Aufrufen des UsernamenSpeichernIntents konnte nicht in den Handler gesprungen werden. Hier war ein kleiner unscheinbarer Tippfehler der Grund unseres Verzweifelns.