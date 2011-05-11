### Read this first

[Salat in four minutes... or less][lightning-talk]

### Prerequisites

All of these deps are figured out for you by SBT (or Maven if that's
how you swing).

### Where can I find help?

Post to our discussion group at [[http://groups.google.com/group/scala-salat/]]

#### Scala 2.7.x

Salat *won't work* with Scala versions below 2.8.x because pickled Scala signatures were introduced with 2.8.0.

#### Scala 2.8.x

Salat is currently compiled against Scala 2.8.1.

#### Scala 2.9.x

Due to issues with dependencies, Salat can't currently be cross-build for any 2.9.0 version after RC1.

We are working to start cross-building 0.0.8-snapshot against 2.9.0.RC3 as soon as possible.

#### scalap

Since Salat depends on `ScalaSigParser` and its family of related
classes, `scalap` is needed.

Scala 2.8.0's `ScalaSigParser` doesn't really work the way Salat expects it to.  Fortunately, the `scalap` artifact which
ships with Scala 2.8.1 works just fine under Scala 2.8.0.

#### Casbah

Latest release of Casbah is needed for `DBObject` operations and, more
importantly, for its array of BSON encoders. Casbah releases are
usually timed to come soon after mongo-java-driver releases, so you'll
get the latest stable version of that as well.

### Getting started: SBT

To use Salat, add these two Maven repositories to your SBT project:

    val novusRels = "repo.novus rels" at "http://repo.novus.com/releases/"
    val novusSnaps = "repo.novus snaps" at "http://repo.novus.com/snapshots/"

You'll need both if you ever decide to switch back and forth between
Salat releases and `SNAPSHOT` versions. Please note that these
repositories will only provide you with Salat artifacts and are in
addition to any others (such as Scala-Tools) that you may already have
in your project.

Then, add the release dependency:

    val salat = "com.novus" %% "salat-core" % "0.0.7" // latest version at time of this writing

Or the snapshot dependency:

    val salat = "com.novus" %% "salat-core" % "0.0.8-SNAPSHOT" // latest version at time of this writing

Then run `sbt update`

### Getting started: Maven

As with SBT, you must add the Maven repos to your `pom.xml` like so:

    <repositories>
        <!-- ...other repositories... -->
        <repository>
            <id>novusRels</id>
            <name>repo.novus rels</name>
            <url>http://repo.novus.com/releases/</url>
        </repository>
        <repository>
            <id>novusSnaps</id>
            <name>repo.novus snaps</name>
            <url>http://repo.novus.com/snapshots/</url>
        </repository>
        <!-- ...other repositories... -->
    </repositories>

The latest release of Salat can then be added as a dependency:

    <dependency>
        <groupId>com.novus</groupId>
        <artifactId>salat-core_2.8.1</artifactId>
        <version>0.0.7</version>
    </dependency>

Or the latest snapshot of Salat:

    <dependency>
        <groupId>com.novus</groupId>
        <artifactId>salat-core_2.8.1</artifactId>
        <version>0.0.8-SNAPSHOT</version>
    </dependency>

### First steps

First we'll set up some sample classes; then, we'll work through some
basic operations.

To run this example, you can create your own project, or clone Salat
from GitHub like so:

    % git clone git://github.com/novus/salat.git

After this, `cd` into the newly created `salat` directory, execute
`sbt update`, and then enter the REPL by running `sbt console`.

Note that for this example to work the classes must be available
somewhere on the classpath (either in a bare directory or in a `.jar`
file) as actual `.class` files. This is because `ScalaSigParser` can
only parse pickled Scala signatures from physical `.class` files, and
classes defined in the Scala REPL do not produce such artifacts.

The model classes in this example are shown in `salat/salat-core/src/test/scala/com /novus/salat/test/model/TestModel.scala`.

#### Usage examples are in the specs

We do try to keep the documentation up to date.  But you can *never* go wrong by looking at our specs in
`salat/salat-core/src/test/scala/com/novus/salat/test/`.

#### Define model classes

Let's create a very simple, slightly contrived data model. There's a
`Company` class that holds a map of `Department` instances, indexed by
a nonsensical textual key. Each department has an optional reference
to an `Employee` instance that is the head honcho; and a list of
`Employee` instances who act as his minions. Lastly, the `Employee`
class has a few simple fields.

Here I'm using `scala.math.BigDecimal` for numbers; other types such
as `Int` or `Double` are also perfectly support. In fact, it is Casbah
and the MongoDB Java driver that help serialize such primitive values;
salat is useful when serializing user-defined case classes.

    case class Employee(name: String, age: Option[Int], annual_salary: Option[BigDecimal])
    case class Department(name: String, head_honcho: Option[Employee], cya_factor: BigDecimal, minions: List[Employee])
    case class Company(name: String, year_of_inception: Int, departments: Map[String, Department])

#### Set up imports

Two imports are necessary for general Salat usage.

    import com.novus.salat._

This first one will get you most externally useful Salat classes plus
a couple of utility functions (such as `grater[X]`. Next, get the
implicit global context:

    import com.novus.salat.global._

One useful import to have is Casbah's blanket import. It'll provide
you with convenient implicit conversions that ease interaction with
`DBObject`-s from Scala code:

    import com.mongodb.casbah.Imports._

Lastly, for this particular example, if you're following along in the
REPL from within a Salat source checkout, get the model classes from our test packages:

    import com.novus.salat.test.model._
    import com.novus.salat.test._

#### Serialize an object

Before anything can be serialized, we must first construct some sample
objects. The last import above will have gotten you a convenience
function called `evil_empire` that's used in Salat's specs. It sets up
a contrived data structure that utilizes the `Company`, `Department`,
and `Employee` classes described above. Let's create a sample object
graph:

    scala> val company = evil_empire
    company: com.novus.salat.test.model.Company = Company(Evil Empire, Inc., ...

Now, let's convert this object to a `DBObject`:

    scala> val dbo = grater[Company].asDBObject(company)
    dbo: com.mongodb.casbah.Imports.DBObject = { "_typeHint" : "com.novus.salat.test.model.Company" , "name" : "Evil Empire, Inc." , ...

That's it! What you get back is a bare `DBObject` (usually an instance
of `BasicDBObject`), which you can insert into MongoDB or simply call
`toString` on (which the Scala REPL did above automatically in order
to show us the object) if you simply want to output some JSON.

#### Deserialize DBObject back to case class instance

Let's perform the reverse operation now. Imagine that `dbo` (created
above as a result of serialization) actually came from MongoDB, or was
parsed from a JSON string. You can now get your original object back:

    scala> val company_* = grater[Company].asObject(dbo)
    company_*: com.novus.salat.test.model.Company = Company(Evil Empire, Inc., ...

This concludes our tour of Salat.

[lightning-talk]: http://repo.novus.com/salat-presentation
