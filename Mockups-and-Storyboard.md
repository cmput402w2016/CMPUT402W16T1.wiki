The API is planned to be accessible as a [RESTful](https://en.wikipedia.org/wiki/Representational_state_transfer) service. Wikipedia has an [example](https://en.wikipedia.org/wiki/Representational_state_transfer#Example) of what a RESTful interface looks like in general.

# Sample REST API Calls
## Get Node ([UC1](https://github.com/cmput402w2016/CMPUT402W16T1/wiki/Requirements-Specification#use-case-1-get_node))
### By Open Street Map ID

    Request:
      Method: GET
      URL: http://webservice/get/node?id=<OSM NODE ID>
      DATA: N/A (GET)

    Sample:
      Request:
        http://webservice/get/node?id=30118710
      Response:
        HTTP 200
        {
          "geohash": "c3xd4jccywz9",
          "osm_id": 30118710,
          "lat": 53.8209846,
          "lon": -113.1125421
        }

### By [Geohash](https://en.wikipedia.org/wiki/Geohash)

    Request:
      Method: GET
      URL: http://webservice/get/node?geohash=<GEOHASH>
      DATA: N/A (GET)

The Geohash is passed in as a GET parameter.

    Sample:
      Request:
        http://webservice/get/node?geohash=c3rpz5z9bft
      Response:
        {
          "geohash": "c3rpz5z9bftn",
          "osm_id": 277612964,
          "lat": 53.4144694,
          "lon": -113.5882937
        }

### By Latitude & Longitude

    Request:
      Method: GET
      URL: http://webservice/get/node?lat=<LATITUDE>&lon=<LONGITUDE>
      DATA: N/A (GET)

The latitude and longitude are passed in as GET parameters.

**Sample:**

    Request:
      http://webservice/get/node?lat=53.700978&lon=-114.510642



**Response:**

    HTTP 200
    {
      "geohash": "c3w96pzyueue",
      "osm_id": 353617442,
      "lat": 53.7009781,
      "lon": -114.5106419
    }

## Post Traffic ([UC#](#))

"Traffic" covers both incident data and traffic data. One developer could store a JSON object of an incident in the `value` field, while another developer could store an integer of the count of cars in the past hour in the `value` field.

**Request:**

      Method: POST
      URL: http://webservice/post/traffic
      DATA:
        {
          "from": {
            "lon": <FROM LONGITUDE>,
            "lat": <FROM LATITUDE>
          },
          "to": {
            "lon": <TO LONGITUDE>,
            "lat": <TO LATITUDE>
          },
          "key": <TRAFFIC KEY>,
          "value" : <TRAFFIC VALUE>
        }

The `from` and `to` can be a longitude & latitude pair, a Geohash string, or an OSM id.

**Sample:**

      Request:
        http://webservice/post/traffic
          {
            "from": {
              "lon": -113.256250743860221,
              "lat": 53.526767659077677
            }
            "to": {
              "lon": -113.256260383048868,
              "lat": 53.526964382345142
            },
            "key": "CARS_PER_HOUR_NORTH",
            "time": 1457115152,
            "value": 25
          }

Once again, `TRAFFIC KEY` and `TRAFFIC VALUE` can be whatever the developer specifies. In this case, the developer wanted to specify the flow of traffic in the north direction (# of Cars per Hour) and when the measurement was taken place.

**Response:**

        HTTP 201
        {
          "from": ,
          "to": ,
          "key": "CARS_PER_HOUR_NORTH",
          "time": 1457115152,
          "value": 25
        }

`CARS_PER_HOUR_NORTH` is the key the developer specified, `1457115152` is the [epoch timestamp](http://www.epochconverter.com/) of when the count was taken place, and `25` is the average number of cars over the past hour.

## Post Traffic Information

**Request:**

      METHOD: POST
      URL: http://webservice/post/traffic
      DATA: JSON Object containing new traffic information (Coordinates, Time interval, # Vehicles)



**Response:**

      DATA: JSON Object containing success or error message