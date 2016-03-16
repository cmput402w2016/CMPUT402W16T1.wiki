## Idea
The basic idea of our traffic sensor simulator is to use historical traffic data to estimate how many cars there would be on the road during a given time stamp. The simulator would then send a request to our API and input the data.

## Implementation
The current implementation of our traffic sensor simulator uses 24 normal distributions for traffic data hourly between two nodes. The normal distributions are populated from traffic data scraped in to JSON files in a folder stored alongside the traffic sensor simulator application.

The data fed in to the simulation is a set of two points (flow of traffic) and the time stamps of an hourly count of cars. The script then creates normal distributions based on the hours of when the counts took place. A function is provided in the script that takes in a time stamp and will produce a value retrieved from the normal distribution that best represents the time provided.

## Possible Improvements
* Interpolate the data for missing hours of data
* Use day-of-the-week for distributions as well if enough data is retrieved

## Data Sources
* [City of Edmonton - Traffic Volumes and Turning Movements](http://www.edmonton.ca/transportation/traffic_reports/traffic-volumes-turning-movements.aspx)
  * Has directional flow for given points in the city
  * Most counts include multiple days