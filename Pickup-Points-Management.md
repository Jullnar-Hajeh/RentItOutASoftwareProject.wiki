#### The pickup points management feature in the RentItOut project enables users to define, modify, and delete pickup points associated with their rental items. These endpoints allow users to manage convenient pickup locations, enhancing the flexibility of the rental experience.

# API Endpoints
* ### POST /pickup-points/add
##### Adds a new pickup point for the authenticated user. This endpoint requires authorization to ensure that only logged-in users can add pickup points, allowing them to specify location details for item pickups.

* ### PUT /pickup-points/edit/{}
##### Edits an existing pickup point with the specified ID for the authenticated user. This endpoint ensures that only the pickup point owner can make updates, allowing them to modify location details as needed.

* ### DELETE /pickup-points/delete/{}
##### Deletes a pickup point with the specified ID for the authenticated user. Authorization is required to ensure that only the owner of the pickup point can remove it from the system.

* ### GET /pickup-points/getPoints/{}
##### Retrieves all pickup points for the specified user ID. This endpoint requires authorization to ensure that only authenticated users can view pickup points, making it easy for users to see available pickup locations based on the owner’s details.
* ### POST /pickup-points/add
##### Adds a new pickup point for the authenticated user. This endpoint requires authorization to ensure that only logged-in users can add pickup points, allowing them to specify location details for item pickups.

* ### PUT /pickup-points/edit/{}
##### Edits an existing pickup point with the specified ID for the authenticated user. This endpoint ensures that only the pickup point owner can make updates, allowing them to modify location details as needed.

* ### DELETE /pickup-points/delete/{}
##### Deletes a pickup point with the specified ID for the authenticated user. Authorization is required to ensure that only the owner of the pickup point can remove it from the system.

* ### GET /pickup-points/getPoints/{}
##### Retrieves all pickup points for the specified user ID. This endpoint requires authorization to ensure that only authenticated users can view pickup points, making it easy for users to see available pickup locations based on the owner’s details.