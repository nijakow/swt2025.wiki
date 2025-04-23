Unsere Semesteraufgabe verfolgt das Ziel, den Wissenszetteltransfer durch eine Download-Funktion zu ermöglichen. Dabei stehen wir vor der Herausforderung, dass der bestehende Zettelstore als zentrale Software nicht verändert werden darf. Um dieses Problem zu lösen, entwickeln wir eine eigenständige Erweiterung in Form eines separaten Services, der mit dem Zettelstore zusammenarbeitet, ohne in dessen interne Struktur einzugreifen. Unsere Architektur folgt daher einem serviceorientierten Ansatz, welcher Modularität, Erweiterbarkeit und Unabhängigkeit gewährleistet. So können Funktionen wie der Download unabhängig vom Kernsystem umgesetzt und bei Bedarf flexibel angepasst werden. 

![System](https://github.com/nijakow/swt2025/blob/main/doc/files/Architecture_System.png?raw=true) ![Logik](https://github.com/nijakow/swt2025/blob/main/doc/files/Architecture_Logik.png?raw=true)

Die von uns entworfene Softwarearchitektur besteht aus mehreren klar getrennten Komponenten. Der Browser stellt die Benutzeroberfläche dar (User Interface), über die Nutzer ihre Anfragen zur Kontexteingrenzung eingeben, relevante Zettel manuell über Checkboxen auswählen und schließlich den Download auslösen können. Diese Eingaben werden über den Webserver entgegengenommen. Der Webserver analysiert die HTTP-Anfrage und leitet sie an die Logik weiter. Nach Ausführung dieser wird die HTTP-Antwort an den Webserver zurückgeschickt. 

Die zentrale Ausführungslogik unserer Software ist in der Programmiersprache Go umgesetzt. Sie verarbeitet die vom Nutzer übermittelten Daten, führt die Kontextsuche nach den eingegebenen Suchbegriffen durch, koordiniert den Zugriff auf relevante Zettel und steuert letztlich den Downloadvorgang. Die für die Kontextsuche erforderlichen Metadaten der Zettel werden über die Datenbank abgerufen. 

Die Datenbank, die über die Zettelstoreinterface angebunden ist, ist verantwortlich für die Verwaltung und Speicherung der Zettel sowie der zugehörigen Metadaten. Unser Zugriff auf diese Daten des Zettelstores erfolgt ausschließlich indirekt über den Zettelstore-Client, da direkte Änderungen am Zettelstore nicht gestattet sind. Der Zettelstore-Client dient als vermittelnde Schicht zwischen unserem System und dem Zettelstore. Die “Datenbank” fungiert somit als Bindeglied zwischen dem bestehenden Zettelstore und unserem ergänzenden System. Die für die Anfrage erforderlichen Zettel werden über eine REST-Anfrage vom Zettelstore abgerufen und über eine REST-Antwort an die “Datenbank” zurückgeliefert. 

Unsere Architektur lässt sich als komplementäres Service-Modell beschreiben: Der Zettelstore stellt einen eigenständigen, stabilen Service dar, während wir mit unserem Download-Service eine zusätzliche, unabhängige Komponente schaffen, die über definierte Schnittstellen mit dem bestehenden System interagiert. Beide Dienste sind für die Endnutzer gleichzeitig verfügbar und arbeiten zusammen, ohne dass bestehende Strukturen verändert werden müssen. 

![Logik](https://github.com/nijakow/swt2025/blob/main/doc/files/Architecture_Logik.png?raw=true)


![Stair](https://github.com/nijakow/swt2025/blob/main/doc/files/Architecture_Stair.png?raw=true)
