# Purpose
The ObservableCollections API is an extension of the [BetterCollection API](https://github.com/Updownquark/Qommons/wiki/BetterCollection-API) which adds several beneficial features, most notably observability and dynamic transformation.

# Added Capabilities
## Observability
The most important feature of ObservableCollections is the ability to observe changes to the collection as they occur.  ObservableCollection's observability has several advantages over typical clunky collection-listening interfaces.
* ObservableCollection is, in fact, a collection.  Some list models (like Java Swing's) fail to even implement Java's own standard List interface.
* Atomicity.  The fundamental observation mechanism on ObservableCollection is to be notified of each operation on a collection as soon as it occurs.  This makes it much easier to maintain derived structures and models, as the changes come one-at-a-time.
* Transactionality.  Though most collection listener interfaces expose the notion of batching, or receiving several (usually related) updates in each event, most standard implementations of these interface have very little ability to utilize this.  Instead, the implementations contain singular add, remove, and set methods, each of which fires an event containing a single change.  ObservableCollection takes advantage of BetterCollection's [Transactionality](https://github.com/Updownquark/Qommons/wiki/BetterCollection-API#transactionality) API and Qommons' [Causable](https://github.com/Updownquark/Qommons/wiki/Causable) API to batch operations within a transaction, even if multiple Collection method calls cause those operations.  This has the potential to drastically reduce the number of change events listeners receive.  And using the Qommons [Causable](https://github.com/Updownquark/Qommons/wiki/Causable) API, those listeners may be able to reduce even further the work they must perform on multiple events with a common cause.
* A standard.  ObservableCollection is agnostic of any particular application and its API is robust enough to use for any list model-like purpose.  Swing UI data model implementations which wrap ObservableCollections are supplied and wrappers around ObservableCollections should be easy to implement for any UI library model interface.  Service interfaces which would typically expose a standard List and then a custom modification listener API can be replaced with an ObservableCollection, which can drive other data models and UI models.

## Dynamic Transformation
A subset of the ObservableCollection API is the Flow API.  ObservableCollection contains the `flow()` method, which returns a `CollectionDataFlow` instance.  CollectionDataFlow contains many methods that produce new CollectionDataFlow instances that are derived from the source using one of many different types of flow operations.  A derived flow instance can be collected into a new ObservableCollection.  This derived collection will maintain a dynamic connection to the root collection's data, but will present it according to the flow operations used to produce it.  The Flow API is a dynamic parallel to Java's Stream API and many Stream operations have a parallel in the Flow API.  See [[Transformations|ObservableCollection-API#transformations]] for a list of available operations.

The Flow API differs from the Stream API in that the Stream API produces an independent, static collection that is the result of a stream operation applied to a collection's content at the point in time that the stream was collected.  But the Flow API produces an ObservableCollection with a dynamic connection to its source, so that its content changes with the source collection's content, according to the flow's configured derivation.  So a collection derived by flow is like the result of a stream operation always applied to the collection's latest state.

Derived collections may be mutable, in which case they will affect the source collection (and so all other collections derived from that source) in a defined way.

Other dynamic transformations that produce values instead of collections are also provided:
* observeSize() provides an observable integer that is the collection's current size
* observeElement(E value, boolean first) provides an ObservableElement (an ObservableValue that also functions as a BetterCollection CollectionElement) provides the first, last, or any element in the collection whose value is equivalent to the given value.
* observeFind(Predicate&lt;? super E>) provides the first, last or any element in the collection whose value passes a given test.
* observeContains(ObservableValue) provides an observable boolean which is always equal to `Collection.contains(value)`
* observeContainsAll(ObservableCollection) provides an observable boolean which is always equal to `Collection.containsAll(collection)`
* observeContainsAny(ObservableCollection) provides an observable boolean which is always equal to `BetterCollection.containsAny(collection)`
* only() provides the value of the only element in the collection, or null if there is not exactly 1 element in the collection
* reduce() provides the scalar result of a binary operation applied to all values in the collection
* minBy()/maxBy() provide the minimum or maximum value in the collection according to a given Comparator

## Formalized Element Equivalence
As mentioned in the [BetterSet](https://github.com/Updownquark/Qommons/wiki/BetterCollection-API#betterset) documentation, even Java's standard Set implementations at times bend or break the Set contract which says that a Set may never contain multiple items for which `item1.equals(item2)`.  The BetterCollection API recognizes this and instead treats element equivalence as an implementation detail of each collection.

The ObservableCollection API formalizes and publicizes this with the Equivalence interface and the `ObservableCollection.equivalence()` method which returns the collection's Equivalence.  Using this interface, custom notions of equivalence can be defined for any type of object and ObservableCollections can be created using these custom equivalence schemes for their value-based search and modification methods as well as ObservableSet distinctness.

# Characteristics
ObservableCollection extends [BetterList](https://github.com/Updownquark/Qommons/wiki/BetterCollection-API#betterlist).  So any ObservableCollection needs to know the position of its elements in terms of indexes.

# Features
The reverse method defined by BetterCollection is overridden in ObservableCollection to produce an ObservableCollection.

# Extensions
## ObservableSet
ObservableSet is an ObservableCollection that extends [BetterSet](https://github.com/Updownquark/Qommons/wiki/BetterCollection-API#betterset).  An ObservableSet may never contain 2 [[equivalent|ObservableCollection-API#formalized-element-equivalence]] values.  Like Java's Set and BetterSet, ObservableSet is mainly a tagging interface and adds no new features.

## ObservableSortedCollection
ObservableSortedCollection is an ObservableCollection that extends [BetterSortedList](https://github.com/Updownquark/Qommons/wiki/BetterCollection-API#bettersortedlist).

ObservableSortedCollection adds the `ObservableElement<E> observeRelative(Comparable<E>, SortedSearchFilter, Supplier<E>)` method, which supplies an observable element whose contents are the result of `BetterSortedList.search(search, filter)` on the sorted collection, or the value supplied by the supplier if the search would return a null element.

## ObservableSortedSet
ObservableSortedSet is an ObservableCollection that extends [BetterSortedSet](https://github.com/Updownquark/Qommons/wiki/BetterCollection-API#bettersortedset).  It also extends ObservableSet and ObservableSortedCollection.

All the headSet/tailSet/subSet methods, as well as the subList and reverse methods, are overridden to return ObservableSortedSets.

# Transformations
## (The Flow API)
The CollectionDataFlow interface contains many methods which produce a new flow instance (flow instances themselves are immutable) representing data derived from the source in some way.  These operations may produce a DistinctDataFlow, which is a CollectionDataFlow that produces an [[ObservableSet|ObservableCollection-API#observableset]] when collected, a SortedDataFlow, which produces an [[ObservableSortedCollection|ObservableCollection-API#observablesortedcollection]], or a DistinctSortedDataFlow, which produces an [[ObservableSortedSet|ObservableCollection-API#observablesortedset]].

* filter().  Produces a flow that may exclude some of the source flow's values.  Will be distinct, sorted, or both as the source is.
* map().  Produces a non-distinct, non-sorted flow whose values are the result of a mapping function applied to the source flow's values.  The order of the flow will be the same as that of the source.
* combine().  Produces a non-distinct, non-sorted flow whose values are the result of a mapping function applied to both the source flow's values and one or more other ObservableValues.  The order of the flow will be the same as that of the source.
* transform().  Basically the same functionality as map() or combine(), but with a better and more customizable API.
* sorted(Comparator).  Produces a sorted flow with the same values as the source flow, but ordered according to the given comparator.
* distinct().  Produces a distinct flow according to the source's [[equivalence|ObservableCollection-API#formalized-element-equivalence]].  Resulting collections will have the same values as the source, but with duplicate equivalent values eliminated.  Various options are available that affect the order of the resulting elements and which source element will be the representative in the distinct collection if there are other equivalent elements.  If the source is sorted, the result will be as well.
* distinctSorted().  Produces a distinct-sorted flow according to a given comparator.
* filterMod().  Produces a flow (distinct, sorted, or both as the source is) that can prevent all or some modifications to the derived collection.  Changes to the source collection will still be represented in the derived collection, but the filter will be applied to any modifications attempted on the derived collection.
* unmodifiable().  A shortcut for `filterMod(f->f.unmodifiable(StdMsg.UNSUPPORTED_OPERATION, true))`.  Prevents any actual modification to the derived collection.  Does not prevent element updates, where the value of an element is set to the same (identical, not equivalent) value it had.
* catchUpdates().  Produces a flow that allows update events, even if its source collection doesn't.  Instead of passing update operations along to the parent and allowing it to handle the change from the bottom up, this collection intercepts them and fires them only to collections produced by this flow.
* flatMap().  Produces a flow containing all elements from the collections produced by a CollectionDataFlow-producing mapping function applied to each of the source's values.  Analagous to Stream.flatMap(Function).
* flattenValues().  Produces a flow containing all the values from the ObservableValues produced by an ObservableValue-producing mapping function applied to each of the source's values.
* cross().  Produces a flow that is "crossed" with another collection, one that will have an element for each element pairing in the two collections.  I.e. the result will have A x B elements where A is the number of elements in the source collection and B is the number of elements in the collection to be crossed with.  Each element will be the result of a distinct combination between an element in the source collection and an element in the collection crossed with.
* whereContained().  Produces a flow containing all of the source's values that are, or are not (as determined by the boolean parameter), also present in another CollectionDataFlow.
* withEquivalence().  Produces a flow with the same data as the source, but whose [[equivalence|ObservableCollection-API#formalized-element-equivalence]] is as specified.  Can be used before distinct() to produce ObservableSets with different equivalence than the source.
* refresh().  Produces a flow with the same data as the source, but that fires an update on all derived elements whenever the given observable fires.  This method is useful when combined with filter or map when the filter or mapping function's results are known to be variable.  The refresh event gives the filtered collection a chance to re-evaluate the source element's inclusion in the derived collection, or allows the mapped collection to recognize that the derived value has changed even though the source hasn't.  The filter or map operation must be called on the refreshed flow (not vice-versa) for this to work.
* refreshEach().  Produces a flow with the same data as the source, but that fires an update for its elements when the observable produced by a mapping function on the source value fires.
* groupBy().  Produces a MultiMapFlow, which can produce an [[ObservableMultiMap|ObservableMap-API#observablemultimap]] whose key set contains all distinct values produced by the given mapping function applied to the source values, and whose values for each key are the source values for which the mapping function produced an equivalent to that key.  The version that accepts a Comparator produces a SortedMultiMapFlow which can produce a ObservableSortedMultiMap.
