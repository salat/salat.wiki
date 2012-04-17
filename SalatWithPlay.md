# Using Salat with Play 2.0

_Disclaimer:_ I don't know anything about the Play framework!  But I can try to help you if Salat doesn't work with Play.

## SBT Plugin

Thanks to Leon Radley for this cool SBT plugin!

[leon/play-salat](https://github.com/leon/play-salat)

## Sample Projects

I can't thank members of the Play community enough for their help in making Salat work with Play framework.

- courtesy of Bjarte Karlsen, [bjartek/computer-database-mongo/](https://github.com/bjartek/computer-database-mongo/)
- courtesy of Alexandre Bedritski, [Mironor/Play-2.0-Scala-MongoDb-Salat-exemple](https://github.com/Mironor/Play-2.0-Scala-MongoDb-Salat-exemple)

And thanks again to Aaron White for his help with Play 1.2.  (That page is now outdated, but is available in the wiki history
if you are interested.)

## A simple model companion

Salat provides a `ModelCompanion` trait to provide easy access to serialization and DAO methods from your model companion
object.

### What do you get?

- convenience methods to convert a model object
  - to and from a `DBObject`
  - to JSON: choose between pretty output, compact output or a lift-json `JObject`
- convenience methods for CRUD operations
  - insert
  - save
  - update
  - remove
- convenience methods for querying
  - typed methods for finding using an ID or a list of IDs
  - count using query criteria or just specifying fields that must be present or absent in your documents
  - `findAll()` returns an `Iterator` typed to your model object

### What do you need to do?

Create a companion object to your model object, and extend `ModelCompanion[ObjectType, ID]`.

`ModelCompanion[ObjectType, ID]` defines `def dao: DAO[ObjectType, ID]`.

`DAO[ObjectType, ID]` is a top-level DAO interface.  You will probably want to supply an instance of `SalatDAO[ObjectType, ID]`,
but as long as you implement `DAO[ObjectType, ID]` you can supply whatever you want.  For instance, you might choose
to extend `SalatDAO[ObjectType, ID]` to create `MyCustomDAO[ObjectType, ID]`.

It is your choice to supply the `dao` instance as a `def`, a `val`, or a `lazy val` in your model companion.

## Model companion example

In the example below, we are using a `Context` provided by Salat.  If you want to use your own custom context, replace
`import com.novus.salat.global._` with an import for your own context.

```scala
package model

import com.novus.salat.global._
import com.novus.salat.annotations._
import com.mongodb.casbah.Imports._
import org.scala_tools.time.Imports._
import com.novus.salat.dao.{ SalatDAO, ModelCompanion }

object MyModel extends ModelCompanion[MyModel, ObjectId] {
  val collection = MongoConnection()("my_db")("my_model_coll")
  val dao = new SalatDAO[MyModel, ObjectId](collection = collection) {}
}

case class MyModel(@Key("_id") id: ObjectId,
                   x: String,
                   y: Int,
                   z: List[Double],
                   d: DateTime)
```

### Usage Examples

See `ModelCompanionSpec`.

```scala
val _id = new ObjectId
val d = new DateTime
val x = "Test"
val y = 99
val z = 1d :: 2d :: 3d :: Nil
val m = MyModel(id = _id, x = x, y = y, z = z, d = d)

// converted to and from DBObject
val dbo = MyModel.toDBObject(m)
val backToModelObject = MyModel.toObject(dbo)
// JSON representations
val prettyJSON = MyModel.toPrettyJson(m)
val compactJSON = MyModel.toCompactJson(m)
val jObject = MyModel.toJson(m)  // now you can work with a JObject using lift-json
// CRUD
val id_* = MyModel.insert(m)  // equal to Some(_id)
MyModel.save(m.copy(z = 0d :: z))
MyModel.update(q = MongoDBObject("_id" -> _id),
    o = MongoDBObject("$set" -> MongoDBObject("x" -> "Test2")),
    upsert = false, multi = false, wc = MyModel.dao.collection.writeConcern)
MyModel.remove(m)
```
