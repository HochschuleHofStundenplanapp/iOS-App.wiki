##  Architektur 
![](https://github.com/HochschuleHofStundenplanapp/iOS-App/blob/Development/Bilder/Architektur.png)
## Logik 
* Alle Einstellungen werden in der Singleton Klasse "Settings" verwaltet
* Vorgenommene Einstellungen werden erst bei drücken des Bestätigung-Buttons übernommen
* Es gibt zwei Instanzen von "Settings", eine Instanz für Einstellungen und eine Andere für die Stundenplan-Ansicht
* Die Instanz vom "Schedule" für die Einstellungen überschreibt bei Bestätigen die Daten der Instanz der Stundenplan Ansicht
* Tupel aus Studiengang und Semester für Studiengang Auswahl im Einstellung Screen.
* Anlegen der Klassen "Semester", "Semesters" 
* Daten werden beim Herunterladen immer mit den vorhandenen verglichen. Die gespeicherten Selektionen werden auf die neuen Daten übertragen
* Identifizierung einer Vorlesung anhand des Namen, Wochentag, Uhrzeit
* Identifizierung eines Studiengangs anhand des Namen