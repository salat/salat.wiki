# Type hinting

Salat uses a type hint field named `_typeHint` to record class information when serializing to `DBObject`.

```scala
  case class Alpha(x: String)

  scala> import com.novus.salat.global._
  import com.novus.salat.global._

  scala> val a = Alpha(x = "Hello world")
  a: com.novus.salat.test.model.Alpha = Alpha(Hello world)

  scala> val dbo = grater[Alpha].asDBObject(a)
  dbo: com.mongodb.casbah.Imports.DBObject = { "_typeHint" :  "com.novus.salat.test.model.Alpha" , "x" : "Hello world"}

  scala> val a_* = grater[Alpha].asObject(dbo)
  a_*: com.novus.salat.test.model.Alpha = Alpha(Hello world)

  scala> a == a_*
  res0: Boolean = true
```

The default is to always use type hints, but you can control the type hint name and behavior.

Normally, the Salat global context will provide what you want:
    import com.novus.salat.global._

But you can control this by using a custom context.

# Type hinting strategies

Salat supports the following type hinting strategies:

- always
- "When necessary"
- never (not recommended!)

Type hints are necessary when you need to support using `@Salat` with a field or collection typed to a trait or an abstract
superclass.  Both *always* and *when necessary* will suport this.

Type hints are also necessary when you want to look up a grater using a `DBObject`.  The only strategy that provides this
flexibility is *always*.

If you never need to use traits or abstract superclasses and always already have a grater in hand to deserialize your
objects, you can technically *never* use type hints.  Caveat emptor.  ***We don't recommend this strategy at all!***

# Customize type hinting with a custom context

Defining a context that always uses type hints, but changes the type hint field name from `_typeHint` to `_t` :

```scala
  package com.novus.salat.test

  import java.math.{MathContext, RoundingMode}
  import com.novus.salat._
  import com.mongodb.casbah.Imports._

  package object custom_type_hint {

  val CustomTypeHint = "_t"

  implicit val ctx = new Context {
      val name = Some("TestContext-Always")
      override val typeHintStrategy = TypeHintStrategy(when = TypeHintFrequency.Always, typeHint = CustomTypeHint)
    }
  }
```


Then, in your code, import your own custom context **instead of** Salat's global context:

```scala
  case class Alpha(x: String)

  scala> import com.novus.salat.test.custom_type_hint._
  import com.novus.salat.test.custom_type_hint._

  scala> val a = Alpha(x = "Hello world")
  a: com.novus.salat.test.model.Alpha = Alpha(Hello world)

  scala> val dbo = grater[Alpha].asDBObject(a)
  dbo: com.mongodb.casbah.Imports.DBObject = { "_t" :  "com.novus.salat.test.model.Alpha" , "x" : "Hello world"}

  scala> val a_* = grater[Alpha].asObject(dbo)
  a_*: com.novus.salat.test.model.Alpha = Alpha(Hello world)

  scala> a == a_*
  res0: Boolean = true
```
