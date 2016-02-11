[User Stories](#US) | [Use Cases](#UC)

# <a name="US">User Stories</a>
1. As a developer, I want to find nodes closest to a certain lat and lon or by ID.
2. As a developer, I want to find ways closest to a certain lat and lon or by node ID(s).
3. As a developer, I want to set the current level of traffic for a specified node.
4. As a developer, I want to set the current level of traffic for a specified way.

# <a name="UC">Use Cases</a>
* [Use Case 1: get_node](#UC1)
* [Use Case 2: get_way](#UC2)

## <a name="UC1">Use Case 1: get_node</a>
* Actors: Developer
* Goal: Get a node
* Trigger: Developer sends a GET request to the Node API route with the precondition values
* Precondition:
  * Developer knows the ID of the node that they want to look up _or_
  * Developer has a lat and lon value where they want to find the nearest node to that location.
* Postcondition:
  * Developer receives the node object matching the specified query criteria, if the criteria is satisfied.


## <a name="UC2">Use Case 2: get_way</a>
* Actors: Developer
* Goal: Get a way
* Trigger: Developer sends a GET request to the Way API route with the precondition values
* Precondition:
  * Developer knows the ID of the way that they want to look up _or_
  * Developer knows the ID of the node that the path would contain
* Postcondition:
  * Developer receives an array of way objects matching the specified query criteria, if the criteria is satisfied.
    * If no ways match the criteria, the empty array will return.
    * If multiple ways match the criteria (a node that is referenced in multiple ways), an array of ways will be returned.
