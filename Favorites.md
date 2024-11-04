#### The favorites feature in the RentItOut project allows users to keep track of items they’re interested in by adding them to their favorites list. This functionality enables users to quickly access and manage their preferred rental items.

# API Endpoints
* ### GET /favorites
##### Fetches all favorite items for the logged-in user. This feature lets users see the items they have previously saved as favorites.

* ### POST /favorites
##### Adds an item to the authenticated user's favorites. The user sends a request to this endpoint with the required information to mark an item as a favorite.
* ### DELETE /favorites/{}
##### Removes a specific item from the authenticated user’s favorites based on the item ID provided in the request parameter. This action requires authorization, ensuring only the user can remove items from their own favorites list.