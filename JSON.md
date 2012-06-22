# JSON

Introduced with 0.0.8-SNAPSHOT, Salat's JSON support leverages [lift-json] to cleanly move between JSON and your model objects.

## Goals

Simplicity.  Flexibility.  Consistency.

- provide JSON serialization that is consistent with `DBObject` behaviour while being customizable for JSON-specific concerns
- avoid model contortions like `Option` parameters that contain boolean values, maps, or collections
- avoid "double entry" annotations, where your model is annotated once for Salat and once for another JSON library

## Supports

- default arguments
- [[Salat annotations|annotations]] - `@Key`, `@Ignore`, `@Persist`, `@Salat`
- customizable date strategy

# Example

Create some model objects in `model/model.scala`:

```scala
package model

import com.novus.salat.annotations._

import org.joda.time.DateTime
import org.bson.types.ObjectId
import com.novus.salat.annotations._

case class Amsterdam(@Key("_id") id: ObjectId,
                     a: String,
                     b: Int,
                     c: Double,
                     d: Boolean,
                     e: DateTime)
```

Create a custom context in `myApp/context.scala`:

```scala
package myApp

import com.novus.salat.{TypeHintFrequency, StringTypeHintStrategy, Context}
import com.novus.salat.json.{StringDateStrategy, JSONConfig}
import org.joda.time.format.ISODateTimeFormat
import org.joda.time.DateTimeZone

package object context {
  implicit val ctx = new Context {
      val name = "json-test-context"
      override val typeHintStrategy = StringTypeHintStrategy(when = TypeHintFrequency.WhenNecessary,
        typeHint = "_t")
      override val jsonConfig = JSONConfig(dateStrategy =
        StringDateStrategy(dateFormatter = ISODateTimeFormat.dateTime.withZone("US/Eastern")))
    }
}
```

Use the following setup in `sbt console`:

```scala
scala> import com.novus.salat._
import com.novus.salat._

scala> import model._
import model._

scala> import myApp.context._
import myApp.context._

scala> import org.scala_tools.time.Imports._
import org.scala_tools.time.Imports._

scala> val id = new org.bson.types.ObjectId
id: org.bson.types.ObjectId = 4fdf3bc2c89cd58b22f27811

scala> val s = "Hello"
s: java.lang.String = Hello

scala> val i = 99 // problems but <-> JSON is no longer one
i: Int = 99

scala> val d = 3.14
d: Double = 3.14

scala> val b = false
b: Boolean = false

scala> val dt =  new DateTime(2011, 12, 28, 14, 37, 56, 8, DateTimeZone.forID("US/Eastern"))
dt: org.joda.time.DateTime = 2011-12-28T14:37:56.008-05:00

scala> val a = Amsterdam(id = id, s = s, i = i, d = d, b = b, dt = dt)
a: model.Amsterdam = Amsterdam(4fdf3bc2c89cd58b22f27811,Hello,99,3.14,false,2011-12-28T14:37:56.008-05:00)
```


# To JSON

## `JObject`

```scala
scala> grater[Amsterdam].toJSON(a)
res0: net.liftweb.json.package.JObject = JObject(List(JField(_id,JObject(List(JField($oid,JString(4fdf3bc2c89cd58b22f27811))))), JField(s,JString(Hello)), JField(i,JInt(99)), JField(d,JDouble(3.14)), JField(b,JBool(false)), JField(dt,JString(2011-12-28T19:37:56.008Z))))
```

## Pretty JSON

```scala
scala> grater[Amsterdam].toPrettyJSON(a)
res1: String =
{
  "_id":{
    "$oid":"4fdf3bc2c89cd58b22f27811"
  },
  "s":"Hello",
  "i":99,
  "d":3.14,
  "b":false,
  "dt":"2011-12-28T19:37:56.008Z"
}
```

## Compact JSON

```scala
scala> grater[Amsterdam].toCompactJSON(a)
res3: String = {"_id":{"$oid":"4fdf3bc2c89cd58b22f27811"},"s":"Hello","i":99,"d":3.14,"b":false,"dt":"2011-12-28T19:37:56.008Z"}
```

# From JSON

```scala
scala> val j = grater[Amsterdam].toCompactJSON(a)
j: String = {"_id":{"$oid":"4fdf3bc2c89cd58b22f27811"},"s":"Hello","i":99,"d":3.14,"b":false,"dt":"2011-12-28T14:37:56.008-05:00"}

scala> val a_* = grater[Amsterdam].fromJSON(j)
a_*: model.Amsterdam = Amsterdam(4fdf3bc2c89cd58b22f27811,Hello,99,3.14,false,2011-12-28T14:37:56.008-05:00)

scala> a_* == a
res0: Boolean = true
```

# Configuring JSON support in the context

JSON specific configuration is provided by `com.novus.salat.json.JSONConfig`.

Currently you can configure:

- date strategy
- ability to output null values

## Type hinting

One question: will you ever need to deserialize JSON output into model objects?

### Yes

If the answer is yes, use the "when necessary" [[type hinting|TypeHints]] strategy with a short type hint key:

```scala
package myApp

import com.novus.salat.{TypeHintFrequency, StringTypeHintStrategy, Context}

package object when_necessary_context {
  implicit val ctx = new Context {
      val name = "json-context"
      override val typeHintStrategy = StringTypeHintStrategy(when = TypeHintFrequency.WhenNecessary,
        typeHint = "_t")
    }
}
```

### No

```scala
package myApp

import com.novus.salat.{NeverTypeHint, Context}

package object never_typehint_context {
  implicit val ctx = new Context {
      val name = "json-context"
      override val typeHintStrategy = NeverTypeHint
    }
}
```

## Date Support

Salat supplies the following options for handling dates in JSON:
-  `StringDateStrategy`
    - serializes dates as strings according to a custom format
    - defaults to [ISO8601] format with UTC time zone for serializing and deserializing dates
-  `TimestampDateStrategy`
    - serializes dates as a unix timestamp
    - deserializes to `Date` or `DateTime` using supplied time zone
    - defaults to UTC time zone when deserializing dates
- `StrictJSONDateStrategy`
    - output dates as an object `$date` as the key and a timestamp as the value
    - defaults to UTC time zone when deserializing dates
- implement `JSONDateStrategy` to produce a custom date serialization

Time zone defaults to `DateTimeZone.UTC`.  To use a different time zone, explicitly supply it: the examples show how to
use `US/Eastern` instead of `UTC`.

### Sample JSON context

This context will serialize JSON representing dates as a unix timestamp:

```scala
package myApp

import com.novus.salat.{ TypeHintFrequency, StringTypeHintStrategy, Context }
import com.novus.salat.json.{StrictJSONDateStrategy, StringDateStrategy, JSONConfig}
import org.joda.time.format.ISODateTimeFormat
import org.joda.time.DateTimeZone

package object context2 {
  implicit val ctx = new Context {
      val name = "json-test-context2"
      override val typeHintStrategy = StringTypeHintStrategy(when = TypeHintFrequency.WhenNecessary,
        typeHint = "_t")
      override val jsonConfig = JSONConfig(dateStrategy = TimestampDateStrategy(zone = DateTimeZone.forID("US/Eastern")))
    }
}
```

```scala
scala> grater[Amsterdam].toPrettyJSON(a)
res0: String =
{
  "_id":{
    "$oid":"4fdf3bc2c89cd58b22f27811"
  },
  "s":"Hello",
  "i":99,
  "d":3.14,
  "b":false,
  "dt":1325101076008
}
```

[lift-json]: https://github.com/lift/lift/tree/master/framework/lift-base/lift-json/
[ISO8601]: http://www.w3.org/TR/NOTE-datetime
[10gen-json]: http://www.mongodb.org/display/DOCS/Mongo+Extended+JSON
