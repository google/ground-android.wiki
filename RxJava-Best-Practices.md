# RxJava Best Practices

TODO: Add an introduction

## Naming Conventions

In order to keep the usage of RxJava clear and consistent, this project adheres to the following set of method naming conventions (replace `Kitten` with for the value emitted by the stream):

### `Completable`

Methods that return completable are typically actions, and should use standard Java naming where the method is named for the action being taken.
 * `Completable saveKittens(List<Kitten> kittens))`

### `Single` and `Maybe`

Methods that asynchronously return `Single` or `Maybe` may be named using the same convention as other Java accessor methods. Example:

  * `Single<Kitten> getKitten()`

### `Observable` and `Flowable`

Methods that return a stream that is not expected to complete during the lifetime ofits enclosing context (view, application, etc.) use the following naming convention:

Returns a stream that may eventually emit one or more items:

  * `Observable<Kitten> getKittenStream()`
 
Returns a stream that emits a single value and completes:

 * `Observable<Kitten> getKittenOnce()`

Returns a stream that emits a value immediately upon subscription, and then eventually emits zero or more additional values during its lifetime.

  * `Observable<String> getKittenOnceAndStream()`

Methods that are expected to emit *n* items and then complete should follow the same pattern as `Single` and `Maybe` above.
