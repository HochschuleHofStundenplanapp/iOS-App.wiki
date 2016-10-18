# Methoden

## create(Event)

Erstellt einen neuen Eintrag im iOS Kalender.
Verwendet die Daten aus dem übergebenen Event Objekt.
Gibt die ID des neu angelegtem Kalendereintrags zurück wenn das Erstellen erfolgreich war.

## update(eventId, Event)

Aktualisiert einen Eintrag im iOS Kalender anhand der ID.
Verwendet dafür die Daten aus dem übergebenen Event Objekten.
Gibt die ID des aktualisiertem Kalendereintrags zurück wenn die Aktualisierung erfolgreich war.

## delete(eventId)

Löscht einen Eintrag aus dem iOS Kalender anhand der ID.
Gibt zurück ob das löschen erfolgreich war.
Löscht den Eintrag nur falls keine Beschreibung angelegt wurde, was auf eine Bearbeitung des Nutzers deutet.

## setAlarm(eventId, alarm[EKAlarm])

Setzt die Benachrichtigungen eines Eintrags im iOS Kalender neu.
Verwendet das alarm Array.

## Kalendersynchronisation

Der Stundenplan soll nur manuell in den Kalender synchronisiert werden, über einen Button in der Titelleiste. Damit falls man für jemand anderen den Stundenplan nachschaut nicht der Stundenplan im Kalender geändert wird.

---
# Code

    import UIKit
    import EventKit

    class Schnittstelle_Kalender: NSObject {
    
        //var calendar : EKCalendar
    
        //Erzeugt Event und schreibt es in Kalender
        func create(event: Event) -> String{
        
            //liefert EventId zurück
            return ""
        }
    
        //Aktualisiert Werte des übergebenem Events
        func update(eventId: String, event: Event) -> String{
        
            //liefert EventId zurück
            return ""
        }

        //Entfernt übergebenes Event
        func delete(eventId: String)-> Bool{
        
            //Erfolgreich? Ja? Nein?
            return false
        }
    
        //Fügt vorhandenem Eintrag Alarm hinzu
        func setAlarm(eventId: String, alarm: [EKAlarm]){
        
        }
    }
