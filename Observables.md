### The obvious question may be asked, why did I write my own observables?

The answer is flexibility.  I looked at [RxJava](https://github.com/ReactiveX/RxJava), and while their system is robust and full-featured, it lacks flexibility.  The Observable class itself is final.  While I can see some of their reasoning for doing this, I felt I wanted the observables I used to be more flexible; specifically, I wanted the base observables to be interfaces, not classes.  With default method implementations in Java 8, observable interfaces made a lot of sense, so I wrote them.

### There are several types of observable structures in ObServe:
* [Observable](https://github.com/Updownquark/ObServe/blob/master/src/main/java/org/observe/Observable.java).  This is the base of the observable structures in ObServe.  An Observable is any single source of change.  Observables may be
  * filtered, to avoid receiving irrelevant values
  * mapped, to transform values into other values
  * combined, to use the values from multiple observables as one
  * limited, via take(int) or takeUntil(Observable), to unsubscribe from an observable after its content is no longer relevant
  * and various other operations.  Custom observable sub-interfaces may also be created that do special things.
* [ObservableValue](https://github.com/Updownquark/ObServe/blob/master/src/main/java/org/observe/ObservableValue.java). ObservableValues parallel as "cold" observables in rxJava.  This is an observable (actually does not extend Observable, but provides the changes() Observable) that always has a value.  Unlike rxJava Observables, this value can be accessed on-demand via the get() method.  An ObservableValue's change is an Observable of [ObservableValueEvent](https://github.com/Updownquark/ObServe/blob/master/src/main/java/org/observe/ObservableValueEvent.java)s.  Each event contains not only the latest value of the observable, but also the previous value (when applicable) and possibly an object representing the source of the change (typically an instanceof Qommons' [Causable](https://github.com/Updownquark/Qommons/wiki/Causable), often an ObservableValueEvent itself).  This extra information enables better tracking.  An ObservableValue may be used identically to a plain Observable using the ObservableValue.value() method.
* [[ObservableCollection|ObservableCollection-API]].  ObservableCollections are collections that can be observed and transformed similarly to Observables.
* [ObservableMap](https://github.com/Updownquark/ObServe/blob/master/src/main/java/org/observe/datastruct/ObservableMap.java). A map implementation that allows observation of map values.
* [ObservableMultiMap](https://github.com/Updownquark/ObServe/blob/master/src/main/java/org/observe/datastruct/ObservableMultiMap.java)  A map for which multiple values may be stored per key.
* [ObservableGraph](https://github.com/Updownquark/ObServe/blob/master/src/main/java/org/observe/datastruct/ObservableGraph.java)  A set of nodes, each of which has a value, connected by edges, each of which also has a value.
