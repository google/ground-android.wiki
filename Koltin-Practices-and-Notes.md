# Kotlin Practices and Notes

This is a (currently informal) page of lessons-learned and notes on using Kotlin as we begin to incorporate it into the ground-android codebase.

## Interoperability

Kotlin has several features that make it easy to interoperate with existing Java code and the JVM. This enables us to adopt Kotlin incrementally. The following sections describe some techniques for interoperation between Java and Kotlin code.

### Provide builders for existing Java callers

Kotlin has first class support for defining [data classes](https://kotlinlang.org/docs/data-classes.html), support for [providing default argument values](https://kotlinlang.org/docs/functions.html#default-arguments), and an [`apply` scope function](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/apply.html) that always returns its receiver. In combination, these features usually make the [builder pattern](https://en.wikipedia.org/wiki/Builder_pattern) unnecessary in Kotlin. 

Unfortunately, Java callers don't have access to all of these features and tend to rely on the builder pattern pervasively. If you convert an existing builder supported value class into idiomatic Kotlin, using the aforementioned features, you'll likely break Java callers since they can no longer access a corresponding builder. Instead, you should provide an idiomatic Kotlin api for Kotlin callers while retaining a builder-based API for Java callers until all callers have migrated to Kotlin. There are a few approaches you can take:

1. Define an inner builder class:

   You can define an explicit builder class in Kotlin that allows Java callers to continue using the converted class as if nothing changed. 

   ```kotlin
   // data class with constructor default values
   data class Foo(val bar: Int = 0, val baz: String = "") {

      fun toBuilder(): Builder = this.Builder().apply {
        bar = this.bar
        baz = this.baz
      }

      inner class Builder {
        var bar: Int = 0
          @JvmSynthetic set // this allows kotlin callers to set these values directly in `apply` while ensuring Java callers only have access to the setters that return the builder instance.
        var baz: String = ""
          @JvmSynthetic set

        fun setBar(newBar: Int): Builder = apply { bar = newBar }
        fun setBaz(newBaz: String): Builder = apply { bar = newBaz }

        fun build(): Foo = Foo(this.bar, this.baz)
      }

      companion object {
        @JvmStatic
        fun builder(): Builder = Builder() // get a builder with defaults
      }
   }
   ```

   With this approach, Java callers can continue to use the class as follows:

   ```java
   Foo.builder().setBar(...).setBaz(...).build()
   // or from an existing instance
   foo.toBuilder().setBar(...).build()
   ```

   While Kotlin callers can use a more idiomatic API:

   ```kotlin
   Foo(baz = "baz") // use default bar
   Foo(bar = 3) // use default baz
   Foo(3, "baz") // set both arguments
   Foo.builder().apply { // you can even use the builder, if desired.
     bar = 3
     baz = "baz"
   }.build()
   ```

2. Use [`@JvmOverloads`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-overloads/) to provide constructors with defaults

   If you'd like to move away from using builders in Java callers as well, Kotlin's `JvmOverloads` annotation will define JVM accessible constructors for each of the variations of a constructor that provides argument defaults. This effectively simulates the default argument functionality in Java:

   ```kotlin
   @JvmOverloads
   data class Foo(bar: Int = 0, baz: String = "") {}
   ```

   ```java
   new Foo(3) // use default baz
   new Foo(3, "baz") // set bar and baz
   ```

   Note that overloads are only generated for defaults in series. The annotation will not, for example, generate an overload in which the first argument takes a default value and the second argument must be provided.

### Hide Kotlin Definitions from Java with `@JvmSynthetic`

Kotlin's [`@JvmSynthetic`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.jvm/-jvm-synthetic/) annotation makes a symbol accessible from Kotlin code but inaccessible in Java. This can be useful when an API needs to support both Java and Kotlin callers.