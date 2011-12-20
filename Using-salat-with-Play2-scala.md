If you encounter runtime exceptions like `IncompatibleClassChangeError: Class myApp.models.Event does not implement the requested interface myApp.models.Endable`, you need a custom salat context.

The following package object fixes it:

```scala
import com.novus.salat._
import play.api._
import play.api.Play.current

package object myApp {
  implicit val ctx = new Context {
    val name = Some("Custom_Classloader")
    classLoaders = Seq(Play.classloader)
  }
}
```

Also, remove `import com.novus.salat.global._` from your DAO class files.