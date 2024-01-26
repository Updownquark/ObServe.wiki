# The ObservableMap API

## The ObservableMap API is a logical extension of the [[ObservableCollection|ObservableCollection-API]] API, exposing other [[Observables|Observables]] as well.

An Observable Map is a [[BetterMap|https://github.com/Updownquark/Qommons/wiki/BetterMap-API]] extension (also a java.util.Map extension) that exposes its key, value, and entry sets as ObservableCollections, and also publishes observables to facilitate complete dynamic understanding of the contents of a map.

ObservableMap has one first-class extension, ObservableSortedMap, an Observable Map whose keys are sorted, which also extends [[BetterSortedMap|https://github.com/Updownquark/Qommons/wiki/BetterMap-API#BetterSortedMap]] (and consequently java.util.NavigableMap).

An Observable Map's key set is an ObservableSet (and an ObservableSortedSet for ObservableSortedMap), as is its entry set.  Its values collection is an ObservableCollection.

ObservableMap has subscribe() and onChange() methods that publish ObservableMapEvents.  This event type extends ObservableValueEvent, with the addition of key and oldKey fields.

ObservableMap also publishes an observe(K key) method that returns an SettableValue that will change with the value mapped to the provided key, and whose set() method allows changing of the value mapped to the key in the map.

A static ObservableMap.build(TypeToken<K> keyType, TypeToken<V> valueType) method is provided, which returns a builder capable of generating a default implementation of an ObservableMap.


# ObservableMultiMap
## An ObservableMultiMap is an observable map-like structure (but that is not related to ObservableMap or java.util.Map) for which any number of values may be present for each key.

ObservableMultiMap extends [BetterMultiMap](https://github.com/Updownquark/Qommons/wiki/BetterMap-API#bettermultimap), a non-observable multi-map interface in the [BetterCollection API](https://github.com/Updownquark/Qommons/wiki/BetterCollection-API).

Similar to ObservableMap, ObservableMultiMap has a key-sorted extension, ObservableSortedMultiMap.

ObservableMultiMap's onChange() and subscribe() methods publish ObservableMultiMapEvents, which are an extension of ObservableMapEvent with the addition of the keyElement (ElementId) and keyIndex fields.

ObservableMultiMap.get(K key) returns an ObservableCollection of values in the map for that key.  This collection, as suggested by the fact that it is observable, is a dynamic connection to the map, and values will be added, removed, or updated in the collection when the map is changed from any source.  The collection may be modifiable, in which case values added, removed, or updated in the collection will affect the map's content for that key.

ObservableMultiMap provides a flow() method similar to [[ObservableCollection|ObservableCollection-API]] that allows the creation of derived ObservableMultiMaps whose content is derived from the source map in specific ways.  The resulting MultiMapFlow allows independent operations on the key and value collections of the multi-map via the [[Flow API|ObservableCollection-API#transformations]] and provides a couple simple transformation methods of its own.  The gather() methods produce the derived ObservableMultiMap.

ObservableMultiMap also provides the singleMap(boolean first) method that returns an ObservableMap with the same key set, but with only one of the values from the multi-map per key.