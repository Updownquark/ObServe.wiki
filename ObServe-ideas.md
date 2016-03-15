These are ideas for the observable DB

 * DB rows are entity instances
 * Each concrete entity type in at least one separate file
  * Option to partition entities based on any sorting function
  * Each partition would have at least one separate file
 * For types or partitions with large numbers of values, could be split into multiple files
 * Instances would take up constant space in file to enable random-access
  * Maintain index to unused locations
 * Have different serialization options
  * Human readable (possibly padded XML)
   * Not human-writable (could violate constant space).  Editor needed.
  * Binary (space-saving)
  * Hybrid (e.g. Qommons JSON)
 * Large data types stored separately
  * Save space: null values would have no entry
 * Large, variable-size types stored differently, one file per value
  * Maintain index of value ID to file path
 * Maintain files/folders to make values easy to navigate
 * Structure indexes to be random-accessible via algorithm given the file size
  * Hash
  * Tree
 * Entities returned by queries or created by inserts would know the constraints associated with their fields and check them at run time
  * Need easy way to disable reference checking temporarily
 * Entity field would be observable

 * Entities are interfaces
  * Instances only created by the DB engine, either on demand (insert), or as result of a query
  * Mirrored by observable entities, share all the same field values
  * Calling setters in entity instances would cause observable events in the mirroring observable entity's observable fields
  * Get observable fields from observable entities by passing in the interface entity's getter method (`EntityIntf::getFieldName`)
   * `<E, F> ObservableValue<F> ObservableEntity<E>.getField(Function<E, F> field);`
    * Implementation invokes the function on a simple proxy to determine which field getter it is

 * Queries would mirror functionality of observable values and collections
  * Map, filter, etc. would not take general Functions, but DBFunctions created by the engine which would allow complex, type-safe transformations and filtering but are recognizable by the query engine.
  * Use the engine to create a query; transform the query to get only the information you're interested in.  Invoke the query to get the observable results.