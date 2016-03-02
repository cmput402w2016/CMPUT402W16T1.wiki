* **Node**: A node represents a specific point on the earth's surface defined by its latitude and longitude. Each node comprises at least an id number and a pair of coordinates.
  * Nodes can be used to define standalone point features. For example, a node could represent a park bench or a water well.
  * Nodes are also used to define the shape of a way. When used as points along ways, nodes usually have no tags, though some of them could. For example, highway=traffic_signals marks traffic signals on a road, and power=tower represents a pylon along an electric power line.
  * A node can be included as member of relation. The relation also may indicate the member's role: that is, the node's function in this particular set of related data elements.
  * url: [OpenStreetMap Node](http://wiki.openstreetmap.org/wiki/Node)

* **Way**: A way is an ordered list of between 2 and 2,000 nodes that define a polyline. Ways are used to represent linear features such as rivers and roads. Way
  * Ways can also represent the boundaries of areas (solid polygons) such as buildings or forests. In this case, the way's first and last node will be the same. This is called a "closed way". Way Closed way
  * Note that closed ways occasionally represent loops, such as roundabouts on highways, rather than solid areas. The way's tags must be examined to discover which it is.
  * Areas with holes, or with boundaries of more than 2,000 nodes, cannot be represented by a single way. Instead, the feature will require a more complex multipolygon relation data structure.
  * url: [OpenStreetMap Way](http://wiki.openstreetmap.org/wiki/Way)


* **Tag**: All types of data element (nodes, ways and relations) can have tags. Tags describe the meaning of the particular element to which they are attached.
  * A tag consists of two free format text fields; a 'key' and a 'value'. Each of these are Unicode strings of up to 255 characters. For example, highway=residential defines the way as a road whose main function is to give access to people's homes.
  * There is no fixed dictionary of tags, but there are many conventions documented on this wiki (starting with the [Map Features](http://wiki.openstreetmap.org/wiki/Map_Features) page). Tag usage can be measured with the Taginfo application. If there is more than one way to tag a given feature, it's probably best to use the most common approach.
  * url: [OpenStreetMap Tag](http://wiki.openstreetmap.org/wiki/Tag)