# RxJava Best Practices

TODO: Add an introduction

## Naming Conventions

In order to keep the usage of RxJava clear and consistent, this project adheres to the following set of method naming conventions (where `<item>` stands for the values emitted by an RX type):

* `get<item>()`: Designates a synchronous accessor of *immutable* data.
  * **example**: `String getUsername()`
* `get<item>Stream()`: Designates a method that returns an RX type that is not expected to complete during the lifetime of the application. 
  * **example**: `Observable<String> getUsernameStream()`
* `get<item>Once()`: Designates a method that returns an RX type that emits a single value and completes.
  * **example**: `Observable<String> getUsernameOnce()`
* `get<item>OnceAndStream()`: Designates a method that returns an RX type that emits a value immediately upon subscription and then continues emitting values. Like `<item>Stream()` types, this entity is not expected to complete during the lifetime of the application.
  * **example**: `BehaviorSubject<String> getUsernameOnceAndStream()`

Other methods that return RX types do not follow a particular convention and should be named according to the semantics of the method. For example, `Single<String> scrambleUsername()`