# Using Salat with Play 2.0

_Disclaimer:_ I don't know anything about the Play framework!  But I can try to help you if Salat doesn't work with Play.

## SBT Plugin

Thanks to Leon Radley for this cool SBT plugin!

[leon/play-salat](https://github.com/leon/play-salat)

## Sample Projects

- courtesy of Bjarte Karlsen, [bjartek/computer-database-mongo/](https://github.com/bjartek/computer-database-mongo/)
- courtesy of Alexandre Bedritski, [https://github.com/Mironor/Play-2.0-Scala-MongoDb-Salat-exemple](https://github.com/Mironor/Play-2.0-Scala-MongoDb-Salat-exemple

## Getting started with the model

Salat provides a `ModelCompanion` trait to provide easy access to serialization and DAO methods from your model companion
object.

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

