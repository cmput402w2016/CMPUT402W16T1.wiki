The API is planned to be accessible as a [RESTful](https://en.wikipedia.org/wiki/Representational_state_transfer) service. Wikipedia has an [example](https://en.wikipedia.org/wiki/Representational_state_transfer#Example) of what a RESTful interface looks like in general.

# Sample REST API Calls
## <a name="get_node">Get Node</a>

The following examples only return **one node** (or an error), which is the "closest" node to the query.

### By [Geohash](https://en.wikipedia.org/wiki/Geohash)

**Request:**

    GET http://webservice/node?geohash=<GEOHASH>

The Geohash is passed in as a GET parameter.

**Sample:**

Request:

    GET http://webservice/node?geohash=c3w81cdw3f9

Note that in the Request and the Response, the geohash of the node is not the same (1 character difference).

Response (200):

    {
      "geohash":"c3w81cdw3f9w",
      "lat":53.446827130392194,
      "lon":-114.5289601944387,
      "osm_id":4009886936,
      "tags":{"power":"\"tower\""}
    }

### By Latitude & Longitude

**Request:**

      GET http://webservice/node?lat=<LATITUDE>&lon=<LONGITUDE>

The latitude and longitude are passed in as GET parameters.

**Sample:**

Request:

    http://webservice/node?lat=53.700978&lon=-114.510642

Response (200):

    {
      "geohash":"c3w96pzyueus",
      "lat":53.700978169217706,
      "lon":-114.51064204797149,
      "osm_id":353617442,
      "tags":{}
    }

### By Open Street Map ID

__This method is the slowest method and should not be used to query. Implemented for development purposes only.__
If lookups need to be made by the OSM ID, the official Open Street Map interface should be used.

    Example: http://www.openstreetmap.org/node/2791725287

**Request**

    GET http://webservice/node?id=<OSM NODE ID>

**Sample**

Request:

    GET http://webservice/node?id=30118710

Response (200):

    {
      "geohash":"c3xd4jccywxw",
      "lat":53.82098455913365,
      "lon":-113.11254194006324,
      "osm_id":30118710,
      "tags":{}
    }

## <a name="get_segment">Get Segment</a>

"Segment" is the nodes that are connected together. This is another representation of OpenStreetMap's way data. The segment api will accept a get request with a geohash parameter and return the connected nodes, along with the tag information associated to the connected node. Applies the same fuzzy logic as get node.

### By GeoHash

**Request**

    GET http://webservice/segment?geohash=<GEOHASH>

**Sample:**

Request

    GET http://webservice/segment?geohash=c3qt1yrw07gh

Response (200)

    {
       "from":"c3qt1yrw07gh",
       "c3qt4n2p4tsp":{  
          "id":"31911027", // This is the Way ID, everything else is an Way Tag
          "surface":"unpaved",
          "highway":"tertiary",
          "source":"Geobase_Import_2009",
          "geobase:acquisitionTechnique":"GPS",
          "name":"Township Road 461",
          "is_in":"Wetaskiwin No. 10, County of,Alberta",
          "attribution":"GeoBase®",
          "lanes":"2"
       },
       "c3qt4n2pg365":{  
          "id":"31911027",
          "surface":"unpaved",
          "highway":"tertiary",
          "source":"Geobase_Import_2009",
          "geobase:acquisitionTechnique":"GPS",
          "name":"Township Road 461",
          "is_in":"Wetaskiwin No. 10, County of,Alberta",
          "attribution":"GeoBase®",
          "lanes":"2"
       },
       "c3qt1yryqqcx":{  
          "id":"31911027",
          "surface":"unpaved",
          "highway":"tertiary",
          "source":"Geobase_Import_2009",
          "geobase:acquisitionTechnique":"GPS",
          "name":"Township Road 461",
          "is_in":"Wetaskiwin No. 10, County of,Alberta",
          "attribution":"GeoBase®",
          "lanes":"2"
       }
    }

### By Lat and Lon

**Request**

    GET http://webservice/segment?lat=<lat>&lon=<lon>

**Sample:**

Request

    GET http://webservice/segment?lat=53.5226906&lon=-113.4945324

Response (200)

    {
      "from":"c3x23reb38wv",
      "c3x23r7gkfzr":{
        "id":"25347318",
        "highway":"residential",
        "name":"Tommy Banks Way NW"
      },
      "c3x23r75k5h4":{
        "id":"339468159",
        "highway":"footway"
      },
      "c3x23xrxuyyg":{
        "id":"25355114",
        "created_by":"Potlatch 0.9c",
        "highway":"residential",
        "name":"87 Avenue NW"
      }
    }

## <a name="post_traffic">Post Traffic</a>

"Traffic" covers both incident data and traffic data. Value is any valid Java Double.

**NOTE:** `key` may contain any ASCII character with the exception of `~`



**Request:**

    POST http://webservice/traffic
      {
        "from": <GEOHASH>,
        "to": <GEOHASH>,
        "key": <TRAFFIC KEY>,
        "timestamp": <TIMESTAMP>,
        "value" : <TRAFFIC VALUE>
      }

or

    POST http://webservice/traffic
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
        "timestamp": <TIMESTAMP>,
        "value" : <TRAFFIC VALUE>
      }

The `from` and `to` are a longitude and latitude pair. They should be specified as close as possible to Nodes represented by Nodes gathered from OSM, as the segment that closest matches the request will be used. Both geohash and lat/lon will be supported.

**Sample:**

Request:

    POST http://webservice/traffic
      {
        "from": {
          "lon": -113.256250743860221,
          "lat": 53.526767659077677
        },
        "to": {
          "lon": -113.256260383048868,
          "lat": 53.526964382345142
        },
        "key": "CARS_PER_HOUR_NORTH",
        "timestamp": 1457115152,
        "value": 25
      }

`TRAFFIC KEY` and `TRAFFIC VALUE` can be whatever the developer specifies. In this case, the developer wanted to specify the flow of traffic in the north direction (# of Cars per Hour) and when the measurement was taken place.

Response (201):

    {
      "from":"c3x2wb3240dw",
      "to":"c3x2wb331v77",
      "timestamp":1457115152,
      "key":"CARS_PER_HOUR_NORTH",
      "value":25.0
    }

`CARS_PER_HOUR_NORTH` is the key the developer specified, `1457115152` is the [epoch timestamp](http://www.epochconverter.com/) of when the count was taken place, and `25` is the average number of cars over the past hour.

**NOTE**: The from and to may not exactly match the provided from and to. The rest api will:

1. Find the closest node to the given 'from' coordinate
2. Get the neighboring nodes that connects to the 'from' node
3. Set the 'to' to be the closest neighbor from the above list of nodes with respect to the given 'to' coordinate

## <a name="get_traffic">Get Traffic</a>
To retrieve the traffic information that is entered in to database, one can retrieve the information or perform statistical analysis on the data.

### Retrieve the closest N traffic incidents by key and location

**Request:**

    GET http://webservice/traffic?lat=<LATITUDE>&lon=<LONGITUDE>&num=<NUMBER OF INCIDENTS>&since=<SINCE TIMESTAMP>&until=<UNTIL TIMESTAMP>&key=<TRAFFIC KEY>

The `key`, `since` and `until` parameters are optional. If `key` is not specified, it will return all matches. If `since` is not specified, the most recent results will be returned.

`since` and `until` should be specified as Epoch timestamps, using the UTC timezone.

**Sample:**

Request:

    GET http://webservice/traffic?lat=53.4144694&lon=-113.2562603&num=1&from=1457400000&to=1457390000&key=CARS_PER_HOUR

Response (200):

    {
      "since": 1457400000,
      "until": 1457390000,
      "location": {
          "lon": -113.2562603,
          "lat": 53.4144694
        },
      "results": [
        "CARS_PER_HOUR" : [
          {
            "from": {
              "lon": -113.256250743860221,
              "lat": 53.526767659077677
            }
            "to": {
              "lon": -113.256260383048868,
              "lat": 53.526964382345142
            },
            "timestamp": 1457392345,
            "value": 25
          },
          {
            "from": {
              "lon": -113.256260383048868,
              "lat": 53.526964382345142
            }
            "to": {
              "lon": -113.256250743860221,
              "lat": 53.526767659077677
            },
            "timestamp": 1457392345,
            "value": 12
          }
        ]
      ]
    }

## Errors
If the api is not followed correctly when queried, an error response json object will be returned in the following form:
```
{
  "error": "Reason for error"
}
```