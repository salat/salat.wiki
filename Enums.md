# Enum support

Salat supports Scala enums as field values, including nested within
`Option`-s, `Seq`-s, and `Map`-s.

Default handling is **by value**.  Available options are **by value** or **by default**.

- See `@EnumAs` in [[Salat annotations|Annotations]] to override default handling on an enum-by-enum basis
- See [[custom Salat context|CustomContext]] to globally override Salat's default enum handling strategy

### What does **by value** mean?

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

### What does **by id** mean?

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