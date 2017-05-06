Salat is a bi-directional Scala case class serialization library that
leverages MongoDB's `DBObject` (which uses BSON underneath) as its
target format. This project is focused on fostering a *DWIM* and
intuitive usage pattern for the end-user's benefit, without
sacrificing run time performance.

### General overview topics

- The [[Quick Start guide|Quick start]] will help you get up and running in a hurry.
- [[Design principles|Design]] that formed the basis of my motivation
  to write this code.
- Read about [[components|Components]] that make up the library and
  their respective roles.
- What [[types|SupportedTypes]] does Salat support?
    - All about [[collection support|Collections]]

### Feature-specific pages

- Using [[Salat annotations|Annotations]] to customize serialization
- How to use [[traits and abstract superclasses with Salat|Traits]]
- How to use Salat's built-in [[DAO support|SalatDAO]] (includes support for [[child collections|ChildCollection]])
- All about [[type hinting|TypeHints]]
- Salat support for [[Scala enums|Enums]]
- Do you need a [[custom Salat context|CustomContext]]?
- [[JSON support|JSON]]

### Framework support

- Using Salat with [[Play 2.0 framework|SalatWithPlay2]]

#### Usage examples are in the specs

We do try to keep the documentation up to date.  But you can *never* go wrong by looking at our specs in
`salat/salat-core/src/test/scala/com/novus/salat/test/`.

### Where can I find help?

Post to our discussion group at [[http://groups.google.com/group/scala-salat/]]

