The API is planned to be accessible as a [RESTful](https://en.wikipedia.org/wiki/Representational_state_transfer) service. Wikipedia has an [example](https://en.wikipedia.org/wiki/Representational_state_transfer#Example) of what a RESTful interface looks like in general.

# Sample REST API Calls
## Get Node
### By Open Street Map ID

    Request:
      Method: GET
      URL: http://webservice/get/node?id=<OSM NODE ID>
      DATA: N/A (GET)

    Sample:
      Request:
        http://webservice/get/node?id=30118710
      Response:
        {
          "geohash": "c3xd4jccywz9",
          "osm_id": 30118710,
          "lat": 53.8209846,
          "lon": -113.1125421
        }

### By GeoHash

    Request:
      Method: GET
      URL: http://webservice/get/node?geohash=<GEOHASH>
      DATA: N/A (GET)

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

    Sample:
      Request:
        http://webservice/get/node?lat=53.700978&lon=-114.510642
      Response:
        {
          "geohash": "c3w96pzyueue",
          "osm_id": 353617442,
          "lat": 53.7009781,
          "lon": -114.5106419
        }

## Post Traffic Incident

    Request:
      Method: POST
      URL: http://webservice/post/incident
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
          "info" : {
            [[[TODO: Extra Information]]]
          }
        }

    Sample:
      Request:
        http://webservice/get/node?id=30118710
          {
            "from": {
              "lon": -113.256250743860221,
              "lat": 53.526767659077677
            }
            "to": {
              "lon": -113.256260383048868,
              "lat": 53.526964382345142
            },
            "info" : {
              [[[TODO: Extra Information]]]
            }
          }
      Response:
        [[[TODO: RESPONSE (JSON of traffic incident)]]]

## Post Traffic Information

    Request:
      METHOD: POST
      URL: http://webservice/post/traffic
      DATA: JSON Object containing new traffic information (Coordinates, Time interval, # Vehicles)
    Response:
      DATA: JSON Object containing success or error message