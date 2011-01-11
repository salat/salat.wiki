Salat supports Scala enums as field values, including nested within
`Option`-s, `Seq`-s, and `Map`-s.

### Example of Scala enum usage

    object EmploymentStatus extends Enumeration {
      val Employed = Value("employed")
      val Fired = Value("fired")
      val OnLeave = Value("learning exotic cooking in jungles of Vietnam")
    }

    case class Employee(name: String, status: EmploymentStatus.Value = EmploymentStatus.Employed)

Enum fields will serialize to whatever `String` value was given to the
particular enum value. Continuing the above example:

    grater[Employee](Employee(name = "max")).asDBObject
    // => { "name": "max", "status": "employed" }
