# Wissenszetteltransfer
## Situation
Im Zettelstore sollen Benutzer:innen die Möglichkeit erhalten, ihre Wissenszettel zu exportieren. Aktuell können Zettel nur im Zettelstore selbst bearbeitet oder gelesen werden. Eine Exportfunktion wird benötigt, um Wissenszettel außerhalb des Systems (Zettelstore) zu teilen.

Es ist nicht erlaubt, den Zettelstore an sich zu verändern.


## **Bewertungskriterien**
Benutzerfreundlichkeit: Der Prozess soll verständlich und einfach durchführbar sein.
Machbarkeit: Es soll für uns Programmierer möglich sein es zu programmieren.
Einfachheit: Es soll simpel aufgebaut und anwendbar sein.
Anpassungsfähigkeit: Es soll möglich und aufwendungsarm sein sich neuen Anforderungen anzupassen.

## **Alternativen**
**A) Commandline Tool**<br>
Entwicklung eines Comandline Tool womit man an Hand von Parametern Zettel exportieren kann.<br>
**B) Bearbeitung Zettelstore**<br>
Den Zettelstore so umprogrammiern das es direkt möglich ist Zettel zu exportieren.<br>
**C) Ergänzender seperater Service**<br>
Entwicklung eines externen Servers worüber man auf die Zettelstore Zettel zugreifen kann um sie zu exportieren.<br>


## **Bewertung**
**A) Comandline Tool**<br>
Es ist hier nicht möglich das all unsere festgelegten Anforderungen erfüllt werden  
**B) Bearbeitung Zettelstore**<br>
Es ist uns nicht erlaubt den Zettelstore zu verändern 
**C) Ergänzender seperater Service**<br>
Es ist einfach und anpassungsfähig und machbar


## **Entscheidung**
**1) Entscheidung Variante:**<br>
Entschieden wurde **Variante C: Ergänzender seperater Service**.<br>
Diese Lösung bietet die besten Aussichtschancen hinsichtlich der Machbarkeit, Benutzerfreundlichkeit, Einfachheit und Anpassungsfähigkeit. Zudem ist der Programmierprozess so verständlicher, einfach durchführbar und kann besser kontrolliert werden.
<br>
**2) Entscheidung Programmiersprache:**<br>
Wir haben uns für die **Programmiersprache GO**, da es in dieser einen von Herr Stern bereitgestellten Zettelstoreclient vorhanden ist, den wir verwenden möchten.
<br>

## **Konsequenzen**
** zu 1) Entscheidung:**<br>
Wir müssen in der Lage sein einen funktionsfähigen Webserver zu entwickeln.
<br>
** zu 2) Entscheidung:**<br>
Wir müsssen die neue Programmiersprache GO erlernen und beherschen können. (positive Konsequenz: ermöglicht die verwendung des Zettelstoreclients)
