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

## segment
* Row Key: `geohash`
* Column Family: node
  * K: `geohash`
    * V: `osm_id`

## traffic
* Row Key: `geohash`_`geohash` (A to B between different nodes. Same node will use the same geohash twice)
* Column Family: data
  * K: `key`_`datetime`
    * V: `val` (Integer)

Keys can include:
* count
* velocity
* obstruction