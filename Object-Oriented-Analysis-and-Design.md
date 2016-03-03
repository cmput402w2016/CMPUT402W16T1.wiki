# HBase Table Schema

## node
* Row Key: `geohash` (12 characters of precision)
* Column Family: data
  * K: lat
    * V: `lat`
  * K: lon
    * V: `lon`
  * K: osm_id
    * V: `osm_id`

## way
* Row Key: `osm_id`
* Column Family: nd
  * K: `indicies`
    * V: `geohash`
* Column Family: tag
  * K: `key`
    * V: `val`

## traffic
* Row Key: `geohash`_`geohash` (A to B between different nodes. Same node will use the same geohash twice)
* Column Family: data
  * K: `key`_`datetime`
    * V: `val` (Integer)

Keys can include:
* count
* velocity
* obstruction