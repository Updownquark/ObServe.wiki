# The ObservableMap API

## The ObservableMap API is a logical extension of the [[ObservableCollection|ObservableCollection-API]] API, exposing other [[Observables|Observables]] as well.

An Observable Map is a [[BetterMap|https://github.com/Updownquark/Qommons/wiki/BetterMap-API]] extension (also a java.util.Map extension) that exposes its key, value, and entry sets as ObservableCollections, and also publishes observables to facilitate complete dynamic understanding of the contents of a map.

ObservableMap has one first-class extension, ObservableSortedMap, an Observable Map whose keys are sorted, which also extends [[BetterSortedMap|https://github.com/Updownquark/Qommons/wiki/BetterMap-API#BetterSortedMap]] (and consequently java.util.NavigableMap).

An Observable Map's key set is an ObservableSet (and an ObservableSortedSet for ObservableSortedMap), as is its entry set.  Its values collection is an ObservableCollection.

ObservableMap has subscribe() and onChange() methods that publish ObservableMapEvents.  This event type extends ObservableValueEvent, with the addition of key and oldKey fields.

ObservableMap also publishes an observe(K key) method that returns an SettableValue that will change with the value mapped to the provided key, and whose set() method allows changing of the value mapped to the key in the map.

A static ObservableMap.build(TypeToken<K> keyType, TypeToken<V> valueType) method is provided, which returns a builder capable of generating a default implementation of an ObservableMap.