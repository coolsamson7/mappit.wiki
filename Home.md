# Introduction


`Mappit` is a Kotlin based mapper framework used to avoid boilerplate and error prone manual mapping code vastly simplifying the implementation of typical use-cases ( DTO/Entity conversions, etc. ) 

The basic idea is to rely on a declarative approach to specify the mapping logic. In contrast to various other - mostly java based - implementations, it is completely non-invasive and does not require any changes to the affected classes ( e.g. by applying annotations ).

Let's look at a simple example:

Assuming classes `ProductEntity`, `productTO` and an immutable data class `Money`, the following DSL would specify the required operations

```kotlin
val mapper = mapper {
    mapping(ProductEntity::class, ProductTO::class) {
        map { path("price", "currency") to path("price", "currency") }
        map { path("price", "value") to path("price", "value") }
        map { properties() except arrayOf("price") }
     }
}
```

and could be used by calling the various `map` methods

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

# API


TODO


