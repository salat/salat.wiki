# Using custom contexts

Usually, importing Salat's own global context will do the trick:
    import com.novus.salat.global._

But if you want to create and use your own custom context, it's quite easy.

## Global key remapping

Let's say that you don't want to keep repeating yourself:

    @Key("_id") id: ObjectId = new ObjectId

In that case, you can define a global key override in a custom context:

```scala
  package com.novus.salat.test

  import com.novus.salat._
  import com.mongodb.casbah.Imports._

  package object global_key_overrides {

    implicit val ctx = new Context {
        val name = Some("TestContext-GlobalKeyOverrides")
    }
    // now remap away to your heart's content
    ctx.registerGlobalKeyOverride(remapThis = "id", toThisInstead = "_id")
  }
```

Then, in your code, import your own custom context **instead of** Salat's global context:

```scala
  case class Beta(@Key("_id") id: ObjectId = new ObjectId, x: String)

  scala> import com.novus.salat.test.global_key_overrides._
  import com.novus.salat.test.global_key_overrides._

  scala> val b = Beta(x = "Hello world")
  b: com.novus.salat.test.model.Beta = Beta(Hello world)

  scala> val dbo = grater[Beta].asDBObject(b)
  dbo: com.mongodb.casbah.Imports.DBObject = { "_typeHint" :  "com.novus.salat.test.model.Beta" ,
  "_id" : { "$oid" : "4dac7fe775e101ed63792313"},
  "x" : "Hello world"}

  scala> val b_* = grater[Beta].asObject(dbo)
  b_*: com.novus.salat.test.model.Beta = Beta(Hello world)

  scala> b == b_*
  res0: Boolean = true
```

## Global type hint changes

See [[type hinting|TypeHints]]

## Global enum handling

    TODO