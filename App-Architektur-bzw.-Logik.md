##  Architektur 
![](https://github.com/HochschuleHofStundenplanapp/iOS-App/blob/Development/Bilder/Architektur.png)

### Network
* Holen aller Daten
* Umwandeln uns speichern
* "Job Done" melden

### TO DO
* Calender Interface
* An welche Klasse soll "Job Done" gemeldet werden

## Logik 
* Alle Einstellungen werden in der Singleton Klasse "Settings" verwaltet
* Vorgenommene Einstellungen werden erst bei drücken des Bestätigung-Buttons übernommen
* Tupel aus Studiengang und Semester für Studiengang Auswahl im Einstellung Screen.
* Daten werden beim Herunterladen immer mit den vorhandenen verglichen. Die gespeicherten Selektionen werden auf die neuen Daten übertragen
* Identifizierung einer Vorlesung anhand des Namen, Wochentag, Uhrzeit
* Identifizierung eines Studiengangs anhand des Namens