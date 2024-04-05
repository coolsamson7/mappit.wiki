# Introduction


`Mappit` is a Kotlin based mapper framework used to avoid boilerplate and error prone manual mapping code vastly simplifying the implementation of typical use-cases ( DTO/Entity conversions, etc. ) 

The basic idea is to rely on a declarative approach to specify the mapping logic. In contrast to various other - mostly java based - implementations, it is completely non-invasive and does not require any changes to the affected classes ( e.g. by applying annotations ).

Let's look at a simple example:

Assuming classes `ProductEntity`, `ProductTO`, `PartEntity`, `PartTO` and an immutable data class `Money`, the following DSL would specify the required operations

```kotlin
val mapper = mapper {
    mapping(ProductEntity::class, ProductTO::class) {
        map { "priceCurrency") to path("price", "currency") }
        map { "priceValue") to path("price", "value") }
        map { "parts") to "parts" deep true }
        map { properties() except arrayOf("price") }
     }

    mapping(PartEntity::class, PartTO::class) {
        map { properties() }
     }
}
```

and could be used by calling one of the various `map` methods, such as

```kotlin
val result = mapper.map<ProductTO>(productEntity)
```
 
Implemented features are
* fully type-safe. All operations are verified according to the involved types 
* easy to read DSL
* one-to-one and wild-card mappings
* integration of constant values as sources
* mapping of paths as source or target operations
* handling of immutable classes ( by collecting constructor arguments ) 
* support of deep mappings, including handling of cycles
* mapping of different collection types in each other ( list, array, ... ) 
* inheritance of mapping definitions
* automatic conversions of the different primitive types ( short, float, etc. ) 
* manual conversions inside a mapping or as a general rule in a mapper

# Performance

As this topic is often touched, `Mappit` is FAST! 

All operations are translated to plain Java-Code which enables performance numbers near manual code...

let's take a look at the details

# API

## Mapper Definition

A mapper is the top-level object that takes care of mapping different objects. For each object combination ( source and target ) appropriate mapping operations need to be declared by specifying mappings via a DSL.

*Example':

```kotlin
mapper {
   mapping(<source-class>, <target-class>) {
      // ...
   }

   ...
}
```

Different mappings are necessary as soon as we require different object kinds to be mapped deep. The mapper has to include the transitive closure of all combinations.

## Mapping

A mapping describes the operations required to map a source object in a target object. It will included a number of `map` functions that specify them 

*Example*:

```kotlin
mapping(<source-class>, <target-class>) {
   map { "name" to "name" }
   ...
}
```

Let's look at the different possibilities.

## One-To-One Mappings


```kotlin
map { <source-property> to <target-property> }
```

The properties are either specified as strings or as property references, e.g.

```kotlin
map { "name" to "name" }
map { Foo::name to Foo::name }
```

## Matching Properties

Often, source and target share the same property names. For this use-case you can specify

All matching properties of the source and target class

```kotlin
map { properties() }
```

All matching named properties of the source and target class

```kotlin
map { properties("foo", "bar") }
```

This can be combined with an except clause 

```kotlin
map { properties("foo", "bar") except arrayOf("bar") }
```

## Deep Mapping

By adding "deep true", the mapper will try to find the corresponding mapping for the referenced source object recursively

This works for both single valued and multi valued properties. In the second case, the most common collection and array types are supported.

## Path mapping 



TODO


