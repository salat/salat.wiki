# Traits and abstract superclasses

With one easy extra step, Salat can handle fields and collections typed to a trait or an abstract superclass.

## Under the hood

By hinting to Salat that this trait or abstract class will be used to type a field or collection containing polymorphic
implementation, the grater can memoize that information.  Salat thus avoids a serious runtime performance hit.

# Compare and contrast

## Without traits

Consider the following arrangement. No traits are used, so no special
annotations are necessary. Salat simply does its job without asking
for any more help.

    case class Company(employees: List[Employee])
    case class Employee(name: String, title: String)

## With traits

In this example, `Company`'s `employees` field is parameterized to a
trait, namely `trait Employee`. To avoid performance degradation at
run time, you must annotate `trait Employee` with the `@Salat`
annotation, as shown below.

    import com.novus.salat.annotations._

    @Salat
    trait Employee { val title: String }
    case class PointyHairedBoss(name: String, title: String = "Pointy-Haired Boss") extends Employee
    case class CodeMonkey(name: String, title: String = "Software Engineer III") extends Employee
    case class Company(employees: List[Employee])