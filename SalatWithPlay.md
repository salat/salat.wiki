# Using Salat with Play: a brief naive tutorial

_Disclaimer:_ I don't know anything about the Play framework!  But I can try to help you if Salat doesn't work with Play.

## Sample Code

Aaron White kindly provided a Github repo with a project that demonstrated the issues using Salat with Play at:

[https://github.com/aaronwhite/salat_play_issue]

I forked it and hacked it up at:

[https://github.com/rktoomey/salat_play_issue]

Since I don't understand the conventions of the Play framework, I probably made a dog's breakfast of making this work, and
I hope that someone who understand Play better than I do can help me make this a better example (more _Playthonic_?).

## Dependencies

Requires Play-Scala 0.9.1, which requires Play 1.2.2 (currently available as 1.2.2 RC1).

## Requires a custom context

Salat needs to know about the Play framework classloader.  So what you need to do is create a custom Salat context that
registers `Play.classloader`.

Carefully read the section on how to create a [[custom Salat context|CustomContext]] and make sure you understand the
section on using .

Your custom context should look something like this:

```scala
package models

import com.mongodb.casbah.commons.Imports._
import com.novus.salat._
import play.Play
import com.mongodb.casbah.MongoConnection

object `package` {

  /**
    * Here is where we define the custom Play serialization context, including the Play classloader.
    */
  implicit val ctx = {
    val c = new Context {
      val name = Some("play-context")
    }

    c.registerClassLoader(Play.classloader)

    c
  }

  object DB {
    val connection = MongoConnection()("salat_play_db")
  }

}
```

# Here's how I did it

_TODO:_ this needs a technical review from someone who knows which end is up with the Play framework.

## Get required versions of Play framework and Play-Scala

Begin by downloading Play 1.2.2 from [http://www.playframework.org/download] and unzip it.  For the purposes of this
tutorial, I unzipped it to my homedir at `~/workspace/play-1.2.2RC1`

Then install Play-Scala 0.9.1:

    ~ $ ~/workspace/play-1.2.2RC1/play install scala-0.9.1
    ~        _            _
    ~  _ __ | | __ _ _  _| |
    ~ | '_ \| |/ _' | || |_|
    ~ |  __/|_|\____|\__ (_)
    ~ |_|            |__/
    ~
    ~ play! 1.2.2RC1, http://www.playframework.org
    ~
    ~ Will install scala-0.9.1
    ~ This module is compatible with: 1.2.2
    ~ Do you want to install this version (y/n)? y
    ~ Installing module scala-0.9.1...
    ~
    ~ Fetching http://www.playframework.org/modules/scala-0.9.1.zip
    ~ [--------------------------100%-------------------------] 2400.0 KiB/s
    ~ Unzipping...
    ~
    ~ Module scala-0.9.1 is installed!
    ~ You can now use it by adding it to the dependencies.yml file:
    ~
    ~ require:
    ~     play -> scala 0.9.1
    ~

## Sorting the dependencies

First I read about how Play handles dependencies:
- [http://www.playframework.org/documentation/1.2/dependency]

Then I updated `conf/dependencies.yml` to reflect the following:

- require Play 1.2.2RC1 (_TODO_: Play supports dynamic revisions but when I tried `play [1.2.2RC1,]` to require 1.2.2RC1 or
greater, this caused dependency failure)
- update Play-Scala from 0.9 to 0.9.1
- make sure that `salat-core` dependency was 0.0.8-SNAPSHOT

```
#Application dependencies
require:
    - play 1.2.2RC1
    - play -> scala 0.9.1:
        transitive: false
    - com.novus -> salat-core_2.8.1 0.0.8-SNAPSHOT
#   - org.slf4j -> slf4j-api 1.5.11
    - ch.qos.logback -> logback-core 0.9.28
    - ch.qos.logback -> logback-classic 0.9.28

#Custom repositories
repositories:

  - Akka:
      type: iBiblio
      root: "http://akka.io/repository/"
      contains:
        - se.scalablesolutions -> *

  - scalatools:
      type: iBiblio
      root: http://scala-tools.org/repo-releases/
      contains:
          - com.mongodb.casbah -> *
          - org.scalaj -> *

  - novus:
      type: iBiblio
      root: "http://repo.novus.com/snapshots/"
      contains:
        - com.novus -> *
```

Then to get rid of existing libs and update to the new ones, I ran

    ~/workspace/salat_play_demo$ ~/workspace/play-1.2.2RC1/play clean
    ~/workspace/salat_play_demo$ ~/workspace/play-1.2.2RC1/play dependencies --sync --verbose

## Setting up a test DAO

The easiest way to test that Salat is working is to create a model object and a DAO to test with.
- Review how to use Salat's built-in [[DAO support|SalatDAO]]

Here's a model object, `User`:

```scala
package models

case class User(_id: ObjectId = new ObjectId,
                 email: String,
                 password: String)
```

And here's `UserDAO` - note that the implicit `Context` object is being provided by the `models` package object.  So is
the `DB` object we're using to supply the MongoDB connection:

```scala
package dao

import com.novus.salat._
import com.novus.salat.dao._
import com.mongodb.casbah.commons.Imports._
import com.novus.salat._

// the implicit ctx is defined in models package object
import models._

object UserDao extends SalatDAO[User, ObjectId](collection = DB.connection("users"))
```

## Ready steady go

Fire up Play to run the tests

    ~/workspace/salat_play_issue$ ~/workspace/play-1.2.2RC1/play test

Point your browser at [http://localhost:9000/@tests] and run the Basic Tests.


