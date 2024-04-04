# Introduction


`Mappit` is a Kotlin based mapper framework used to avoid boilerplate and error prone manual mapping code vastly simplifying the implementation of typical use-cases ( DTO/Entity conversions, etc. ) 

The basic idea is to rely on a declarative approach to specify the mapping logic. In contrast to various other - mostly java based - implementations, it is completely non-invasive and does not require any changes to the affected classes ( e.g. by applying annotations ).

Let's look at a simple example:

Assuming classes `ProductEntity`, `productTO` and an immutable data class `Money`, the following dal would specify the required operations

```kotlin
val mapper = mapper {
    mapping(ProductEntity::class, ProductTO::class) {
        map { path("price", "currency") to path("price", "currency") }
        map { path("price", "value") to path("price", "value") }
        map { properties() except arrayOf("price") }
     }
}
```

and could be called by

```kotlin
val result = mapper.map< ProductTO >(productEntity)
```
 


