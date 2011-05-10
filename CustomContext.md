# Do you need a custom Salat context?

Probably not!  Usually, importing Salat's own global context will do the trick:
    import com.novus.salat.global._

The purpose of a custom context is to globally override some default in Salat `Context` you just can't live with,
for whatever reason.

- First, define a custom context in a package object
- ***Stop*** importing `com.novus.salat.global._`
- Import your own custom context everywhere instead.

***Please be careful: accidentally mixing implicit contexts can cause severe tire damage.***

In the example below, use your custom context by replacing `import com.novus.salat.global._` with `import foo.custom_context._`
everywhere you need to supply an implicit `ctx` val:

```scala
  package foo

  import com.novus.salat._

  package object custom_context {

    implicit val ctx = new Context {
        val name = Some("Custom Context")

        // some overrides or custom behavior
    }
  }
```

## Global key remapping

Let's say that you don't want to keep repeating yourself:

    @Key("_id") id: ObjectId = new ObjectId

In that case, you can define a global key override in a custom context - the example below will remap `id` to `_id` :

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
  case class Beta(id: ObjectId = new ObjectId, x: String)

  scala> import com.novus.salat.test.global_key_overrides._
  import com.novus.salat.test.global_key_overrides._

  scala> val b = Beta(x = "Hello world")
  b: com.novus.salat.test.model.Beta = Beta(4dac7fe775e101ed63792313,Hello world)

  scala> val dbo = grater[Beta].asDBObject(b)
  dbo: com.mongodb.casbah.Imports.DBObject = { "_typeHint" :  "com.novus.salat.test.model.Beta" ,
  "_id" : { "$oid" : "4dac7fe775e101ed63792313"},
  "x" : "Hello world"}

  scala> val b_* = grater[Beta].asObject(dbo)
  b_*: com.novus.salat.test.model.Beta = Beta(4dac7fe775e101ed63792313,Hello world)

  scala> b == b_*
  res0: Boolean = true
```

## Global type hint changes

See [[type hinting|TypeHints]]

## Global enum handling

    TODO