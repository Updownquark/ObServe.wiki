# Purpose
The ObservableCollections API is an extension of the [BetterCollection API](https://github.com/Updownquark/Qommons/wiki/BetterCollection-API) which adds several beneficial features, most notably observability and dynamic transformation.

# Added Capabilities
## Observability
The most important feature of ObservableCollections is the ability to observe changes to the collection as they occur.  ObservableCollection's observability has several advantages over typical clunky collection-listening interfaces.
* ObservableCollection is, in fact, a collection.  Some list models (like Java Swing's) fail to even implement Java's own standard List interface.
* Atomicity.  The fundamental observation mechanism on ObservableCollection is to be notified of each operation on a collection as soon as it occurs.  This makes it much easier to maintain derived structures and models, as the changes come one-at-a-time.
* Transactionality.  Though most collection listener interfaces expose the notion of batching, or receiving several (usually related) updates in each event, most standard implementations of these interface have very little ability to utilize this.  Instead, the implementations contain singular add, remove, and set methods.  ObservableCollection takes advantage of BetterCollection's [Transactionality](https://github.com/Updownquark/Qommons/wiki/BetterCollection-API#transactionality) API to batch operations within a transaction, even if multiple methods cause those operations.  This has the potential to drastically reduce the number of change events listeners receive.  And using the Qommons Causable API, those listeners may be able to reduce even further the work they must perform on multiple events with a common cause.
* A standard.  ObservableCollection is agnostic of any particular application and its API is robust enough to use for almost any list model-like purpose.  Swing UI data model implementations which wrap ObservableCollections are supplied and any UI library model interfaces should be compatible with the ObservableCollection API.  Services which would typically expose a standard List and then a custom modification listener API can be replaces with an ObservableCollection, which can drive other data models and UI models.

# Dynamic Transformation
**(The Flow API)**
ObservableCollection contains the `flow()` method, which returns a `CollectionDataFlow` instance.  CollectionDataFlow contains many methods that produce new CollectionDataFlow instances that are derived from the source using one of many different types of flow operations.  A derived flow instance can be collected into a new ObservableCollection.  This derived collection will maintain a dynamic connection to the root collection's data, but will present it according to the flow operations used to produce it.  Most flow operations are parallel to operations in Java's Stream API, including filtering, mapping, sorting, distinctness, and flattening.

The Flow API differs from the Stream API in that the Stream API produces an independent, static collection that is result of a stream operation applied to a collection's state at the point in time that the stream was collected.  But the Flow API produces an ObservableCollection with a dynamic connection to its source, so that its content changes with the source collection's content, according to the flow's derivation.  So a collection derived by flow is like the result a stream operation always applied to the collection's latest state.

Derived collections may be mutable, in which case they will affect the source collection (and so all other collections derived from that source) in a defined way.

Other dynamic transformations that produce values instead of collections are also provided:
* observeSize() provides an observable integer that is the collection's current size
* observeElement() provides an ObservableElement (an ObservableValue that also functions as a BetterCollection CollectionElement) provides the first, last, or any element in the collection whose value is equivalent to the given value.
* observeFind() provides the first, last or any element in the collection whose value passes a given test.
* observeContains(ObservableValue) provides an observable boolean which is always equal to `Collection.contains(value)`
* observeContainsAll(ObservableCollection) provides an observable boolean which is always equal to `Collection.containsAll(collection)`
* observeContainsAny(ObservableCollection) provides an observable boolean which is always equal to `BetterCollection.containsAny(collection)`
* only() provides the value of the only element in the collection, or null if there is not exactly 1 element in the collection
* reduce() provides the scalar result of an operation applied to all values in the collection
* minBy()/maxBy() provide the minimum or maximum value in the collection by a given Comparator


* filter().  Produces a flow that may exclude some of the source flow's values.
* map().  Produces a flow whose values are the result of a mapping function applied to the source flow's values.
* combine().  Produces a flow whose values are the result of a mapping function applied to both the source flow's values and one or more other ObservableValues.
* sorted(Comparator).  Produces a flow with the same values as the source flow, but ordered according to the given comparator.  