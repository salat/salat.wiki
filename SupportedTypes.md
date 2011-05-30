# Supported types

## BSON support

Salat delegates serialization for most common types to Casbah's BSON support:

- String
- Boolean
- Int
- Double
- Long
- ObjectID
- Date
- UUID

Make sure that Casbah's BSON encoding hooks are in scope:

    com.mongodb.casbah.commons.conversions.scala.RegisterConversionHelpers()

### DateTime support

``org.joda.time.DateTime`` support requires registering Casbah's DateTime encoding hook in addition to Casbah's other conversion helpers:

    com.mongodb.casbah.commons.conversions.scala.RegisterJodaTimeConversionHelpers()

## Salat support

Salat provides support for converting the following types to something BSON serializes natively:

- Char is serialized as String
- Float is serialized as Double
- BigDecimal is serialized as Double
    - precision and rounding mode are preserved - see the section on BigDecimal handling in [[custom Salat contexts|CustomContext]] for details.
- BigInt is serialized as Long

## Context handling

- [[Scala enums|Enums]]
- embedded case classes
- embedded case classes typed to a trait or abstract superclass annotated with ``@Salat`` - see [[traits and abstract superclasses with Salat|Traits]] for details.

## Options

Any supported type is also supported as an ``Option``.

## Collections

Salat supports any supported collection type parameterized to any supported type.

See [[collection support|Collections]] for a complete list of supported collection types.

# Support your own types

You can support other types by creating custom BSON hooks.

Refer to ``com.mongodb.casbah.commons.conversions.scala.JodaDateTimeHelpers`` to get started.

# Unsupported types

- Nested inner classes (as used in Cake pattern)
- A class typed at the top-level to a trait or an abstract superclass
- ``com.mongodb.DBRef``

# Troubleshooting serialization problems

Salat tries to provide the benefit of the doubt by passing things it doesn't understand down to Casbah.

This means that your object can be serialized but you will encounter an exception from Salat when you try to deserialize.
This is actually good news because the Salat exception should give you everything you need to post on the mailing list
and get the problem fixed.

First, update to the latest snapshot of ``salat-core`` and try again.

If that doesn't fix the problem, post to the mailing list.
