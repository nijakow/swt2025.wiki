# Wissenszetteltransfer
## Situation
Im Zettelstore sollen Benutzer:innen die Möglichkeit erhalten, ihre Wissenszettel zu exportieren. Aktuell können Zettel nur im Zettelstore selbst bearbeitet oder gelesen werden. Eine Exportfunktion wird benötigt, um Wissenszettel außerhalb des Systems (Zettelstore) zu teilen.

Es ist nicht erlaubt, den Zettelstore an sich zu verändern.


## **Bewertungskriterien**
**Benutzerfreundlichkeit:** Der Prozess soll verständlich und einfach durchführbar sein.<br>
**Machbarkeit:** Es soll für uns Programmierer:innen möglich sein, es zu programmieren.<br>
**Einfachheit:** Es soll simpel aufgebaut und anwendbar sein.<br>
**Anpassungsfähigkeit:** Es soll möglich und aufwandsarm sein, sich neuen Anforderungen anzupassen.<br>

## **Alternativen**
**A) Commandline Tool**<br>
Entwicklung eines Commandline Tool, womit man anhand von Parametern Zettel exportieren kann.<br>
**B) Bearbeitung Zettelstore**<br>
Den Zettelstore so umprogrammieren, dass es direkt möglich ist, Zettel zu exportieren.<br>
**C) Ergänzender separater Service**<br>
Entwicklung eines externen Servers, worüber man auf die Zettelstore Zettel zugreifen kann, um sie zu exportieren.<br>


## **Bewertung**
**A) Commandline Tool**<br>
Es ist hier nicht möglich, dass all unsere festgelegten Anforderungen erfüllt werden.<br>
**B) Bearbeitung des Zettelstores**<br>
Es ist uns nicht erlaubt, den Zettelstore zu verändern.<br>
**C) Ergänzender separater Service**<br>
Diese Option ist einfach, anpassungsfähig und machbar.<br>


## **Entscheidung**
**1) Entscheidung Variante:**<br>
Entschieden wurde **Variante C: Ergänzender separater Service**.<br>
Diese Lösung bietet die besten Erfolgsaussichten hinsichtlich der Machbarkeit, Benutzerfreundlichkeit, Einfachheit und Anpassungsfähigkeit. Zudem ist der Programmierprozess dadurch verständlicher, einfacher durchführbar und besser kontrollierbar.
<br>
**2) Entscheidung Programmiersprache:**<br>
Wir haben uns für die **Programmiersprache Go**, da in dieser ein von Herrn Stern bereitgestellter Zettelstore-Client vorhanden ist, den wir verwenden möchten.
<br>

## **Konsequenzen**
**Zu 1) Entscheidung:**<br>
Wir müssen in der Lage sein, einen funktionsfähigen Webserver zu entwickeln.

**Zu 2) Entscheidung:**<br>
Wir müssen die neue Programmiersprache Go erlernen und beherrschen können. (Positive Konsequenz: Dies ermöglicht die Verwendung des Zettelstore-Clients.)
