Use of traits requires one easy extra step in defining your data
model. The reasons are too long to explain here, but the gist of it is
that hinting to Salat that a trait will be used in polymorphic
collections that contain objects serializable by Salat will help avoid
some serious performance hits at run time.

Let's compare and contrast.

### Without traits

Consider the following arrangement. No traits are used, so no special
annotations are necessary. Salat simply does its job without asking
for any more help.

    case class Company(employees: List[Employee])
    case class Employee(name: String, title: String)

### With traits

In this example, `Company`'s `employees` field is parameterized to a
trait, namely `trait Employee`. To avoid performance degradation at
run time, you must annotate `trait Employee` with the `@Salat`
annotation, as shown below.

    import com.bumnetworks.salat.annotations._

    @Salat
    trait Employee { val title: String }
    case class PointyHairedBoss(name: String, title: String = "Pointy-Haired Boss") extends Employee
    case class CodeMonkey(name: String, title: String = "Software Engineer III") extends Employee
    case class Company(employees: List[Employee])
