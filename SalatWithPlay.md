# Using Salat with Play 2.0

_Disclaimer:_ I don't know anything about the Play framework!  But I can try to help you if Salat doesn't work with Play.

## SBT Plugin

Thanks to Leon Radley for this cool SBT plugin!

[https://github.com/leon/play-salat]

## Sample Projects

- courtesy of Bjarte Karlsen, [https://github.com/bjartek/computer-database-mongo/]
- courtesy of Alexandre Bedritski, [https://github.com/Mironor/Play-2.0-Scala-MongoDb-Salat-exemple]

## Getting started with the model

Salat provides a `ModelCompanion` trait to provide easy access to serialization and DAO methods from your model companion
object.



```scala
object MyModel extends ModelCompanion[MyModel, ObjectId] {
  val collection = MongoConnection()(SalatSpecDb)(MyModelColl)
  val dao = new SalatDAO[MyModel, ObjectId](collection = collection) {}
}

case class MyModel(@Key("_id") id: ObjectId,
                   x: String,
                   y: Int,
                   z: List[Double],
                   d: DateTime)
```

