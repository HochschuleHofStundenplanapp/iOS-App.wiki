```

//lädt alle Studiengänge vom Server
//Wahl ob Sommer oder Wintersemester mit WS uns SS
func loadCourses(?) -> Courses{
   xxx
}  

//lädt einen Stundenplan
//Wahl des Studiengangkürzel, Semester, WS uns SS
func loadSchedule(?) -> Schedule{
    xxx
}

//lädt alles Stundenplanänderungen
//Wahl des Studiengangkürzel, Semester, WS uns SS
func loadChanges(?) {
    xxx
}

Zurückgelieferte Models:

Course {
   contraction : String
   nameDe: String
   nameEn: String
   semester: [String]
}

Courses {
  courses : [Course]
}

Lecture {
  id: Int
  name: String
  docent: String
  type: String
  group: String
  starttime: NSDate
  endTime: NSDate
  startdate: NSDate
  enddate: NSDate
  day: String
  room: String
}

Schedule {
  schedule : [Lecture]
}

ChangedLecture {
  id: Int
  name: String
  docent: String  
  comment: String
  oldDay: String
  oldTime: NSDate
  oldDate: NSDate
  oldRoom:  String
  newDay: String
  newTime: NSDate
  newDate: NSDate
  newRoom:  String
}

Changes {
  changes: [ChangedLecture]
}

```