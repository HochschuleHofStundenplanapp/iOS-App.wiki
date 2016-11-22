# Kalendersynchronisation

Der Stundenplan soll nur manuell in den Kalender synchronisiert werden, über einen Button in der Titelleiste. Damit falls man für jemand anderen den Stundenplan nachschaut nicht der Stundenplan im Kalender geändert wird.

# Methoden

## init()

Prüft ob der Kalender für unsere App bereits existiert. Falls dieser noch nicht existiert, wird ein neuer Kalender erzeugt und der Identifier in ScheduleCalendarID abgelegt, ansonsten wird nur der Identifier in unsere Variable gespeichert.

## createCalendar()

Erzeugt einen eigenen Kalander mit dem Standard Kalender Identifier.

## removeCalendar() -> Bool

Löscht den Kalander mit dem angegebenem Kalender Identifier. 
Bei erfolgreichem Löschen wird true, bei Fehlern false zurückgegeben.

## create(p_EKEvent)

Erstellt einen neuen Eintrag im iOS Kalender.
Verwendet die Daten aus dem übergebenen EKEvent Objekt.
Gibt die ID des neu angelegtem Kalendereintrags zurück wenn das Erstellen erfolgreich war.

## update(p_eventId, p_EKEvent)

Aktualisiert einen Eintrag im iOS Kalender anhand der ID.
Verwendet dafür die Daten aus dem übergebenen EKEvent Objekten.
Gibt die ID des aktualisiertem Kalendereintrags zurück wenn die Aktualisierung erfolgreich war.

## delete(p_eventId, p_withNotes)

Löscht einen Eintrag aus dem iOS Kalender anhand der ID.
Gibt zurück ob das löschen erfolgreich war.
Löscht den Eintrag falls p_withNotes auf false gesetzt nur falls keine Beschreibung angelegt wurde, was auf eine Bearbeitung des Nutzers deutet, ansonsten auch mit Beschreibung.

---
# Code

    import UIKit
    import EventKit

    class Schnittstelle_Kalender: NSObject {
    
        //var calendar : EKCalendar
    
        //Erzeugt Event und schreibt es in Kalender
        func create(p_event: EKEvent) -> String{
        
            //liefert EventId zurück
            return ""
        }
    
        //Aktualisiert Werte des übergebenem Events
        func update(p_eventId: String, p_event: EKEvent) -> String{
        
            //liefert EventId zurück
            return ""
        }

        //Entfernt übergebenes Event
        func delete(p_eventId: String, p_withNotes: Bool?=false)-> Bool{
        
            //Erfolgreich? Ja? Nein?
            return false
        }
    }
