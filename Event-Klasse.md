Die Event Klasse ist für ein Event (Termin) gedacht.

---
# Code
    class Event {
        eventID?: String
        title: String
        startDate: Date
        endDate: Date
        location: String
        description: String

        //Konstruktor
        public Event (title: String, startDate: Date, endDate: Date, location: String, description: String, eventID?: String) {
            self.title = title
            self.startDate = startDate
            self.endDate = endDate
            self.location = location
            self.description = description
            self.eventID = eventID
        }
        getter
        setter
    }