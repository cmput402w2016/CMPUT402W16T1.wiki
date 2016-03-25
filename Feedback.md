# Project Part 1

Total mark: 20.5/30 (68%)

## Requirements specification (2)
* The node/way object doesn't seem to contain information about traffic, then why would I want to get a node/way?
* Good use of HTTP methods.
* A node can have multiple tags with the same key?
* Some functionality is not in the requirements:
  * Team 1 has to provide a service that can be used by the other groups to insert traffic information.  For example, the other teams may send a request with a set of observations with location (or node id), direction(north, south,..), time, etc.  The attributes will have to be discussed with the other teams.
  * In order to generate a realistic simulation, you need a statistical model for the nodes/ways.  For example, you need to know that on Fridays at 6 p.m., the volume of traffic in the High Level Bridge is around x. Here you can find examples of traffic data in the city, and then you can store something like that or derive a more concise model. Link
  * Note: Eleni will try to get the data from the spreadsheet with latitude and longitude, so you can use it in your simulator.
 
## User Interface (2)
* The services traffic information, and traffic incident are not defined in the requirements.
* Input and output defined as JSON Object, but no specific format (name of attributes, organization of elements, time as unix timestamp or as a date?) is provided.
  * This service seems to be processing one record at a time for traffic information.  This can cause a huge load on the server.  Probably the sensors will post traffic information every n seconds/minutes containing one or several readings.  In other words, I think the input should accept a JSON with an array of incidents/traffic information.
* What's the interface I can use to change a parameter in your simulation?
 
## OOA (3)
* The diagram is clean and easy to read.
* The diagram only shows information about the map, but not about traffic, incidents or statistical parameters for simulation.
* The ER diagram shows some data types, such as VARCHAR, that are common in relational databases, however, HBase doesn't have types as VARCHAR, and they would have to implement the variable length of the string.  I don't think you want to implement that, that is ok.  But what I think is that you have not read enough about HBase.
* I would have like to see the design of the tables, including the rowkey, which is essential in this kind of databases.
 
## Release Planning (4)
Very well detailed plan with specification of all tasks divided into phases of a WBS.
In the tasks section, you have not stated the % of completion for the tasks that are considered finished and dated between Feb2-11. If the tasks have been rescheduled or have changed update the chart. And remember to track the progress of activities.
 
## Tool use of Git/Wiki/Issues (5)
* Good use of Wiki and Git
 
## Glossary (4.5)
* In general, good explanation of the terms.
* It says: “There is no fixed dictionary of tags, but there are many conventions documented on this wiki (starting with the Map Features page)”.  I couldn't find the page or any other convention.

***

# Project Part 2
Total mark: 32.5/35 (93%)

## Code Documentation (4)
* Although some classes and methods don't have comments (Location, Traffic, RESTController, malformedRequestResponse()), the names of the variables and classes make them self-documented.  Nevertheless, some parts can be documented better, such as postTraffic(), and String TRAFFIC_URI.
* Some code  (postTraffic() in HbaseController, for example) is commented out without an explanation.
* cluster_prep.sh script doesn't have a description.

## Code Release of Prototype (4.5)
* Clean code, easy to read and well structured.
* TrafficHandler.handle() is perhaps too long.  Probably, ExtractMethod can be applied to some parts of the method.
* The services are tested from a shell script.  An end-to-end test was not necessary. The functionality could have been tested with Junit, as, and probably it would have been easier for the team.
* The cluster is already up and running with all the software needed by the other teams.

## Tangible Demo (5)
* The demo showed the other teams what they can do with the services created by Team 1.

## Design (4.5)
* The design of the schema is flexible.
* The use of geohashing to encode provides good performance on location-based queries.
* The schema design is adequate for the problem.
  * My only concern is in the traffic table, as Hbase partitions the tables based on rowkey and column family. But in the current design there is only one column family, and each rowkey will have associated millions of cells, eventually. Probably, it is better to integrate (at least part of) the datetime in the rowkey, like in OpenTSDB. Another option would be to create column families based on datetime.

## Release Planning (5)
* Release plan updated with tasks and status of completion with contribution of team members
* Kiuwan report was produced and action plan provided.
* Choices motivated and commented in the wiki.

## GIT/Wiki/Issues (4.5)
* Good use of the tools, but most of the work was concentrated in the last week.
* Kent's github account doesn't seem to be well configured to push his commits.
* Comments like “hope this works lol” are not very descriptive.

## Addressing Feedback (5)
* Feedback was addressed appropriately