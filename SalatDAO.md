# SalatDAO

SalatDAO is a simple extensible DAO pattern that you can use out of box or as the basis for your own DAO implementation.

SalatDAO tries to use typing intelligently to eliminate a lot of boilerplate persistence logic from your code:

- SalatDAO find methods return an `MongoCursor` that extends `Iterable` typed to your case class.  You can limit, skip, sort
and then call `toList` on your results.
- Insert, update, save and remove methods use `WriteConcern` to keep everything on the same thread and return a Mongo
`CommandResult` so your code can evaluate whether things worked and decide how to handle it.
- SalatDAO projections return on-the-spot typed results to further get rid of unnecessary repetitive result set deserialization
- Support for [[child collections|ChildCollection]]

## Getting started

`com.novus.salat.dao.SalatDAO` is an abstract classe templated to two types:
- a case class which extends Salat's `CaseClass`, itself a convenience type for `Any with Product`
- an id which extends `Any`

```scala
  import com.novus.salat._
  import com.novus.salat.global._
  import com.novus.salat.annotations._
  import com.novus.salat.dao._
  import com.mongodb.casbah.Imports._
  import com.mongodb.casbah.MongoConnection

  case class Alpha(@Key("_id") id: Int, x: String)

  object AlphaDAO extends SalatDAO[Alpha, Int](collection = MongoConnection()("test_db")("test_coll"))
```
## Inserting

When you insert a single instance of your case class, SalatDAO returns an `Option` typed to your id.

```scala
  val alpha1 = Alpha(id = 1, x = "alpha1")
  // if everything went OK, this method will return Some(1)
  val _id = AlphaDAO.insert(alpha1)
```

You can also choose to insert more than one case class and get back a `List` typed to your id:

```scala
  val alpha2 = Alpha(id = 2, x = "alpha2")
  val alpha3 = Alpha(id = 3, x = "alpha3")
  val alpha4 = Alpha(id = 4, x = "alpha4")
  // if everything went OK, this method will return List[Int] containing Some(2), Some(3) and Some(4)
  val _ids = AlphaDAO.insert(alpha2, alpha3, alpha4)
```

## Finding

Find using a Mongo query in the form of a `DBObject`, just like you would normally query a Mongo collection.  The difference
here is that your results will come back as a typed Mongo cursor that also implements `Iterable`.  Much more convenient!

```scala
   val results = AlphaDAO.find(ref = MongoDBObject("_id" -> MongoDBObject("$gte" -> 2)))
        .sort(orderBy = MongoDBObject("_id" -> -1)) // sort by _id desc
        .skip(1)
        .limit(1)
        .toList // yay!
```

You can find one using a typed id:

```scala
  val a = AlphaDAO.findOneByID(id = 4)    // returns Some(alpha4)
```

Or bring back a list of ids in response to a query:

```scala
  // idList will be List[Int](3, 4)
  val idList = AlphaDAO.ids(MongoDBObject("_id" -> MongoDBObject("$gt" -> 2)))
```

## Updating

Updating takes the normal Mongo parameters of a `DBObject` query, a `DBObject` or case class typed update, and boolean
parameters for upsert and multi.

```scala
  // if everything went ok, cr.ok() should be true
  val cr = AlphaDAO.update(MongoDBObject("_id" -> 3), MongoDBObject("x" -> "***alpha3***"), false, false)

 // you could also supply the update in the form of a case class
  val cr2 = AlphaDAO.update(MongoDBObject("_id" -> 3), alpha3.copy(x = "***alpha3***"), false, false)
```

## Saving

You can save a case class:

```scala
  // if everything went ok, cr.ok() should be true
  val cr = AlphaDAO.save(alpha3.copy(x = "***alpha3***"))
```

## Removing

Similarly, you can remove a case class:

```scala
  // if everything went ok, cr.ok() should be true
  val cr = AlphaDAO.remove(alpha4)
```

## Projections

Projections are an easy way to query a collection and bring back a result typed to `Option` or results typed to `List`.

Projections can be very useful when you have a field typed to Option[T] where you want to bring back results typed to
List[T] populated only with defined values.

Projections can be used to bring back primitive results:

```scala
  case class Theta(@Key("_id") id: ObjectId = new ObjectId, x: String, y: String)

  object ThetaDAO extends SalatDAO[Theta, ObjectId](collection = MongoConnection()("test_db")("theta_coll"))

  val theta1 = Theta(x = "x1", y = "y1")
  val theta2 = Theta(x = "x2", y = "y2")
  val theta3 = Theta(x = "x3", y = "y3")
  val theta4 = Theta(x = "x4", y = "y4")
  val theta5 = Theta(x = "x5", y = null)
  ThetaDAO.insert(theta1, theta2, theta3, theta4, theta5)

  // value is Some("y1")
  val projection = ThetaDAO.primitiveProjection[String](MongoDBObject("x" -> "x1"), "y")

  // this brings back List("y1", "y2", "y3", "y4")
  val projectionList = ThetaDAO.primitiveProjections[String](MongoDBObject(), "y")
```

Or results typed to a case class:

```scala
  case class Nu(x: String, y: String)
  case class Kappa(@Key("_id") id: ObjectId = new ObjectId, k: String, nu: Nu)

  object KappaDAO extends SalatDAO[Kappa, ObjectId](collection = MongoConnection()("test_db")("kappa_coll"))

  val nu1 = Nu(x = "x1", y = "y1")
  val nu2 = Nu(x = "x2", y = "y2")
  val nu3 = Nu(x = "x3", y = "y3")

  val kappa1 = Kappa(k = "k1", nu = nu1)
  val kappa2 = Kappa(k = "k2", nu = nu2)
  val kappa3 = Kappa(k = "k3", nu = nu3)
  KappaDAO.insert(kappa1, kappa2, kappa3)

  // value is Some(nu1)
  val projection = KappaDAO.projection[Nu](MongoDBObject("k" -> "k1"), "nu")

  // value is List(nu2, nu3)
  val projections = KappaDAO.projections[Nu](MongoDBObject("k" -> MongoDBObject("$in" -> List("k2", "k3"))), "nu")
```