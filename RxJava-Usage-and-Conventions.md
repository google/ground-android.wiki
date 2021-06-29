## Annotations

We've defined annotations to help document our use of RxJava observables and communicate their properties. When you declare a new RxJava value, following the [best practices](#best-practices) listed below, annotate the declaration using an appropriate annotation from the following list:

- [`@Hot`](https://github.com/google/ground-android/blob/master/gnd/src/main/java/com/google/android/gnd/rx/annotations/Hot.java): Indicates the Rx value is a *hot* observable. Hot observables emit values regardless of whether they have any active subscriptions. This means that subscribers may not receive every value emitted by the observable depending on when they subscribed. In other words, it's possible to subscribe to a hot observable "too late" and miss some of its emitted values. Additionally, hot observables support sharing the underlying sequence of emitted values with multiple observers. Hot observables tend to begin emitting items upon creation and don't support executing side effects on subscription.
- [`@Cold`](https://github.com/google/ground-android/blob/master/gnd/src/main/java/com/google/android/gnd/rx/annotations/Cold.java): Indicates the Rx value is a *cold* observable. Cold observables do not emit values until they have an active subscriber. This means that subscribers will receive all values emitted by the observable, barring the effects of operations that filter values or terminate the subscription before all values are processed. Unlike hot observables, cold observables cannot share their sequence of values with multiple observers. When a new observer subscribes to a cold observable, it effectively subscribes to a new copy of the underlying sequence of values the observable emits. The underlying sequence of values each observer receives can also differ depending on how the sequence is produced. 

### Annotation Elements

Both the `Hot` and `Cold` annotations also have the following elements that further describes the properties of the Rx value that they annotate. Each property is a boolean value that, when true, implies the observable has the behaviors detailed in the property's description:

- `errors`: Indicates whether or not the observable can emit errors. When observables emit errors, they'll need to be explicitly handled downstream either in another observable or in a subscription.
- `replays`: Indicates whether or not the observable will emit previously emitted elements on new subscriptions. An observable can replay all of its elements or only a specific subset. For example, [`BehaviorProcessor`s](http://reactivex.io/RxJava/javadoc/io/reactivex/processors/BehaviorProcessor.html) emit the last emitted item and all subsequent items to new subscribers.
- `stateful`: Indicates whether or not the observable maintains some form of internal state. If an observable is stateful, its emitted items are not independent, and observers must have access to the complete stream of values in order to properly process the observables emissions. 
- `terminates`: Indicates whether or not the observable reaches a final state at which point it ceases to emit values. When this value is false, the observable is considered infinite and will continue to emit values to subscribers indefinitely.

By default, `Cold` observables have the following properties:

- `errors`: `true`
- `replays`: `false`
- `stateful`: `false`
- `terminates`: `true`

By default, `Hot` observables have the following properties:

- `errors`: `true`
- `replays`: `false`
- `stateful`: `false`
- `terminates`: `false`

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

