## Idea
The basic idea of our traffic sensor simulator is to use historical traffic data to estimate how many cars there would be on the road during a given time stamp. The simulator would then send a request to our API and input the data.

## Implementation
The current implementation of our traffic sensor simulator uses 24 normal distributions for traffic data hourly between two nodes. The normal distributions are populated from traffic data scraped in to JSON files in a folder stored alongside the traffic sensor simulator application.

The data fed in to the simulation is a set of two points (flow of traffic) and the time stamps of an hourly count of cars. The script then creates normal distributions based on the hours of when the counts took place. A function is provided in the script that takes in a time stamp and will produce a value retrieved from the normal distribution that best represents the time provided.

## How-To Run

### Converter

  1. Get the data (Do one of the following):

    a. Download the [data.csv](https://github.com/cmput402w2016/CMPUT402W16T1/raw/317e8115948138c15f70907a7ca5f2f5d43474c0/data/edmonton_traffic_data.csv) from the repository

    b. Download the data from [https://www.dropbox.com/s/cjzxwsr6z73wxab/EdmontonTrafficDB%20%281%29.7z?dl=0](https://www.dropbox.com/s/cjzxwsr6z73wxab/EdmontonTrafficDB%20%281%29.7z?dl=0) and run the following query, then save it to a .csv file: `SELECT S.latitude, S.longitude, T.direction, DATEDIFF("s", '1 Jan 1970', T.event_date_time) AS ts, T.count FROM Sites S INNER JOIN TrafficEvents T ON S.site_id = T.site_id WHERE S.latitude IS NOT NULL ORDER BY S.latitude, S.longitude, T.direction, DATEDIFF("s", '1 Jan 1970', T.event_date_time)`

  2. Run the jar with the options '-c <PATH TO DATA.CSV> --host <http://REST_API_SERVER>'. e.g.: `-c data/edmonton_traffic_data.csv --host http://mapcore.cloud.cybera.ca`

  3. It might take a while, as it interacts with the database to find the closest node and its neighbors.

### Simulator

  1. Once the data is prepared, run the simulator by running the jar with the options `-s <http://REST_API_SERVER>`. e.g.: `-s http://mapcore.cloud.cybera.ca`

  2. The simulator will wait until the hour, and then run the simulation on all data found inside the data/simulation directory.

## Possible Improvements for Future Implementations:
* Interpolate the data for missing hours of data
* Use day-of-the-week for distributions as well if enough data is retrieved
* Crowd-source/verify that the data locations are correct. Right now their locations are taken from Google APIs, so they may be some that are inaccurate. 

## Data Sources
* [City of Edmonton - Traffic Volumes and Turning Movements](http://www.edmonton.ca/transportation/traffic_reports/traffic-volumes-turning-movements.aspx)
  * Has directional flow for given points in the city
  * Most counts include multiple days
* [Beta City YEG](http://betacity.ca/2015/10/27/city-of-edmonton-traffic-count-scrape/)
  * Same source as above, but with location data from Google.