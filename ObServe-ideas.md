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