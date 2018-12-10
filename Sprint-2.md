Sprint 2

### Ziele des Sprints:
* Model ausbauen und mit Handlern verbinden
* Username erkennen fertig stellen für alle Namen (AMAZON.DE_Vorname)
* restliche Handler implementieren
* Frage Klasse und Antwort Klasse zusammenführen
* Dynamo DB versuchen einzubauen als Spielerdatenbank
* neue/aktualisierte Testklassen (Sonarqube/JUnit)

### Wie funktioniert der Skill?


* Alexa, stelle nächste Frage! - Alexa stellt eine Frage aus der richtigen Kategorie und dem richtigen Level

* Alexa, die Antwort ist: der Zweite! - Alexa speichert die Antwort und vergeicht sie mit der richtige Antwort

* Alexa bewerte die gegebene Antwort und gibt im Falle einer falsch Antwort die richte Antwort aus

### Grenzen 


* Momentan gibt es nur jeweils eine Frage pro Kategorie -außer Gedächtnistraining- und Level

### UML Diagramm

##### Sequenzdiagramm

![](https://raw.githubusercontent.com/sweIhm-ws2018-19/skillproject-di-6/Sprint-2/Sequenzdiagramm%20Sprint%202.png)# 

### Auftretende Fehler


* Unser Skill wird auf travis.ci gebaut, aber die Alexa Console findet beim testen unseren BraingainStreamHandler nicht. Wir haben den Fehler bisher noch nicht gefunden.

* Als wir versuchten unseren funktionierenden Code von unserem Skill nochmal ausprobiert haben, bekamen wir den selben fehler wie oben.

### Sonstiges


* Die DynamoDB wurde verworfen zugunsten von Serialisierung


