# Enum support

Salat supports Scala enums as field values, including nested within
`Option`-s, `Seq`-s, and `Map`-s.

Default handling is **by value**.  Available options are **by value** or **by id**.

- See `@EnumAs` in [[Salat annotations|Annotations]] to override default handling on an enum-by-enum basis
- See [[custom Salat context|CustomContext]] to globally override Salat's default enum handling strategy

## Type aliases are not supported!

Due to difficulties with the way type aliases are represented in pickled Scala signatures, Salat does not support
type aliases like this for enums:

### Will not work

With this setup, if you `import WeekDay._` you can then refer to `WeekDay`, not `Weekday.Value`.

```scala
package model

object WeekDay extends Enumeration {
    type WeekDay = Value
    val Mon, Tue, Wed, Thu, Fri, Sat, Sun = Value
}

package object days {
  import WeekDay._

  // benefit of type alias - after the import you can say WeekDay instead of WeekDay.Value
  def isWorkingDay(d: WeekDay) = ! (d == Sat || d == Sun)
}
```

### Will work

```scala
package model

object WeekDay extends Enumeration {
    val Mon, Tue, Wed, Thu, Fri, Sat, Sun = Value
}

package object days {
  import WeekDay._

  def isWorkingDay(d: WeekDay.Value) = ! (d == Sat || d == Sun)
}
```

## What does **by value** mean?

```scala
  object EmploymentStatus extends Enumeration {
    val Employed = Value("employed")
    val Fired = Value("fired")
    val OnLeave = Value("learning exotic cooking in the jungles of Vietnam")
  }

  case class Employee(name: String, status: EmploymentStatus.Value = EmploymentStatus.Employed)
```

Enum fields will serialize to whatever `String` value was given to the
particular enum value. Continuing the above example:

```scala
  grater[Employee](Employee(name = "Horace")).asDBObject
  // => { "name": "Horace", "status": "employed" }
```

## What does **by id** mean?

```scala
  object EmploymentStatus extends Enumeration {
    val Employed = Value("employed")
    val Fired = Value("fired")
    val OnLeave = Value("learning exotic cooking in the jungles of Vietnam")
  }

  case class Employee(name: String, status: EmploymentStatus.Value = EmploymentStatus.Employed)
```

Enum fields will serialize to whatever `Int` value was given to the
particular enum value. Continuing the above example:

```scala
  grater[Employee](Employee(name = "Horace")).asDBObject
  // => { "name": "Horace", "status": 0 }
```