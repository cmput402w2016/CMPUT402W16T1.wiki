[User Stories](#US) | [Use Cases](#UC)

# <a name="US">User Stories</a>
1. As a developer, I want to find nodes closest to a certain lat and lon or by ID.
2. As a developer, I want to find ways closest to a certain lat and lon or by node ID(s).
3. As a developer, I want to set the current level of traffic for a specified node.
4. As a developer, I want to set the current level of traffic for a specified way.
5. As a developer, I want to get the current level of traffic for a specified node.
6. As a developer, I want to get the current level of traffic for a specified way.
7. As a developer, I want to delete the current level of traffic for a specified node.
8. As a developer, I want to delete the current level of traffic for a specified way.

# <a name="UC">Use Cases</a>
* [Use Case 1: get_node](#UC1)
* [Use Case 2: get_way](#UC2)
* [Use Case 3: add_node_tag](#UC3)
* [Use Case 4: edit_node_tag](#UC4)
* [Use Case 5: delete_node_tag](#UC5)
* [Use Case 6: add_way_tag](#UC6)
* [Use Case 7: edit_way_tag](#UC7)
* [Use Case 8: delete_way_tag](#UC8)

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


## <a name="UC3">Use Case 3: add_node_tag</a>
* Actors: Developer
* Goal: Add a tag within a node
* Trigger: Developer sends a POST request to the Node API route with the precondition values
* Precondition:
  * Developer knows the ID of the node that they want to specify
  * Developer knows the String name of the tag that they want to create
  * Developer knows the String value of the tag that they want to create
* Postcondition:
  * Developer receives a HTTP 201 response that the tag has been created _or_
  * Developer receives a HTTP 400 response with a message indicating why the tag creation failed


## <a name="UC3">Use Case 4: edit_node_tag</a>
* Actors: Developer
* Goal: Edit a tag within a node
* Trigger: Developer sends a PUT request to the Node API route with the precondition values
* Precondition:
  * Developer knows the ID of the node that they want to specify
  * Developer knows the String name of the tag that they want to edit
  * Developer knows the String value of the tag that they want to edit
* Postcondition:
  * Developer receives a HTTP 202 response that the tag has been edited _or_
  * Developer receives a HTTP 400 response with a message indicating why the tag editing failed


## <a name="UC3">Use Case 5: delete_node_tag</a>
* Actors: Developer
* Goal: Delete a tag within a node
* Trigger: Developer sends a DELETE request to the Node API route with the precondition values
* Precondition:
  * Developer knows the ID of the node that they want to specify
  * Developer knows the String name of the tag that they want to delete
* Postcondition:
  * Developer receives a HTTP 204 response that the tag has been deleted _or_
  * Developer receives a HTTP 400 response with a message indicating why the tag deletion failed


## <a name="UC6">Use Case 6: add_way_tag</a>
* Actors: Developer
* Goal: Add a tag within a way
* Trigger: Developer sends a POST request to the Way API route with the precondition values
* Precondition:
  * Developer knows the ID of the way that they want to specify
  * Developer knows the String name of the tag that they want to create
  * Developer knows the String value of the tag that they want to create
* Postcondition:
  * Developer receives a HTTP 201 response that the tag has been created _or_
  * Developer receives a HTTP 400 response with a message indicating why the tag creation failed


## <a name="UC7">Use Case 7: edit_way_tag</a>
* Actors: Developer
* Goal: Edit a tag within a way
* Trigger: Developer sends a PUT request to the Way API route with the precondition values
* Precondition:
  * Developer knows the ID of the way that they want to specify
  * Developer knows the String name of the tag that they want to edit
  * Developer knows the String value of the tag that they want to edit
* Postcondition:
  * Developer receives a HTTP 202 response that the tag has been edited _or_
  * Developer receives a HTTP 400 response with a message indicating why the tag editing failed


## <a name="UC8">Use Case 8: delete_way_tag</a>
* Actors: Developer
* Goal: Delete a tag within a way
* Trigger: Developer sends a DELETE request to the Way API route with the precondition values
* Precondition:
  * Developer knows the ID of the way that they want to specify
  * Developer knows the String name of the tag that they want to delete
* Postcondition:
  * Developer receives a HTTP 204 response that the tag has been deleted _or_
  * Developer receives a HTTP 400 response with a message indicating why the tag deletion failed