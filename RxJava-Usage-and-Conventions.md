## Best Practices

### Side effects

Do not alter state or do actual work in Rx streams via side effects defined by `doOn...()` methods; state mutation logic and actual work should generally be done by the Observer passed to `subscribe().

Exceptions: In some cases, maintaining functional purity comes at great cost to readability. This is generally the case when we need to peek at the stream at an intermediate step, as with logging or updating progress spinners in the UI. 
We use `doOnSubscribe`, `doOnNext()`, etc. in those cases to avoid needing to wrap and unwrap the stream to pass needed intermediate state through to the Observer.

See [Intro to RxJava - PART 3 - Taming the sequence](https://github.com/Froussios/Intro-To-RxJava/blob/master/Part%203%20-%20Taming%20the%20sequence/1.%20Side%20effects.md) for a useful primer on the uses and pitfalls of side effects in RxJava.

## Naming Conventions

In order to keep our usage of RxJava clear and consistent, we adhere to a few simple naming conventions outlined here.

### Completable

Methods that return completable are typically actions, and should use standard Java naming where the method is named for the action being taken.
 * `Completable saveKittens(List<Kitten> kittens))`

### Single and Maybe

Methods that asynchronously return `Single` or `Maybe` may be named using the same convention as other Java accessor methods. Example:

  * `Single<Kitten> getKitten()`

### Observable and Flowable

Methods that return a stream that is not expected to complete during the lifetime of its enclosing context (view, application, etc.) use the following naming convention:

Returns a stream that may eventually emit one or more items:

  * `Observable<Kitten> getKittenStream()`
 
Returns a stream that emits a single value and completes:

 * `Observable<Kitten> getKittenOnce()`

Returns a stream that emits a single value shortly after subscription, and then continues to emit additional values as necessary.

  * `Observable<String> getKittenOnceAndStream()`

Methods that are expected to emit *n* items and then complete should follow the same pattern as `Single` and `Maybe` above (e.g., `getKittens()`).

## Threading

Ground includes several longer running operations like calls to the local and remote data stores that must be run in a background thread, with results appearing in the UI, which is rendered on Android's "main" thread. There are a few gotchas with RxJava that we seek to avoid by standardizing our usage of related [`subscribeOn()`](http://reactivex.io/documentation/operators/subscribeon.html) and [`observeOn()`](http://reactivex.io/documentation/operators/observeon.html) operators for thread switching.

### subscribeOn(Schedulers.io()) upstream

Since `subscribeOn()` determines which thread a stream will run on, regardless at what point in the chain it appears, we would be tempted to declare it at the point of subscription for consistency and simplicity. 

Since coordinating operators use the threads they interact with ([RxJava/#6428](https://github.com/ReactiveX/RxJava/issues/6428#issuecomment-472317163)), however, streams created inside `flatMap()` would run on the main thread, regardless of whether a background thread is specified with `subscribeOn` on the outer stream. For that reason, we push the use of `subscribeOn()` upstream, as close to the actual background work as is reasonable. For example, we would do this where we interact with DAOs:

```java
  return db.featureDao()
      .findById(featureId)
      .subscribeOn(Schedulers.io());
```

### observeOn(AndroidSchedulers.mainThread()) before subscribe()

Since it's usually our ViewModels which subscribe to the output of streams, we usually want to ensure we're doing so on the UI (main) thread. For example:

```java
  disposeOnClear(
      addFeatureClicks
        .observeOn(AndroidSchedulers.mainThread())
        .subscribe(this::onFeatureClick));
```

### observeOn(..) not needed with LiveDataReactiveStreams.fromPublisher()

`LiveDataReactiveStreams.fromPublisher()` converts Rx streams into `LiveData` objects, which always operate on the UI thread. In these cases `observeOn()` is superfluous.

