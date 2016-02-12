The API is planned to be accessible as a [RESTful](https://en.wikipedia.org/wiki/Representational_state_transfer) service. Wikipedia has an [example](https://en.wikipedia.org/wiki/Representational_state_transfer#Example) of what a RESTful interface looks like in general.

# Sample REST API Calls
## Get Node

    Request:
      Method: GET
      URL: http://webservice/get/node?id={id}
      DATA: N/A
    Response:
      DATA: JSON Object containing Node, or error message

## Post Traffic Incident

    Request:
      METHOD: POST
      URL: http://webservice/post/incident
      DATA: JSON Object containing new traffic incident (Coordinates, Severity, Start time? End time?)
    Response:
      DATA: JSON Object containing success or error message

## Post Traffic Information

    Request:
      METHOD: POST
      URL: http://webservice/post/traffic
      DATA: JSON Object containing new traffic information (Coordinates, Time interval, # Vehicles)
    Response:
      DATA: JSON Object containing success or error message