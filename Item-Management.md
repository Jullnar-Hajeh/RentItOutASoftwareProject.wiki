#### The item management feature in the RentItOut project allows users to browse available rental items, as well as add, edit, or delete their own items. This functionality makes it easy for users to view all items, search for specific ones, and manage their listings.

# API Endpoints
* ### GET /items
##### Retrieves all items available on the platform. This endpoint provides users with a list of items that can be rented, making it easier to browse through available options.

* ### GET /items/search
##### Searches for items based on criteria provided in the request (e.g., keywords or filters). This endpoint allows users to quickly find specific items they are interested in renting.

* ### POST /items/add
##### Allows an authenticated user to add a new item to the platform. This endpoint requires authorization and allows users to specify item details, making the item available for others to view and rent.

* ### PUT /items/edit/{}
##### Allows an authenticated user to edit the details of an existing item they own. This endpoint requires the item ID in the request parameter and authorization to ensure that only the item owner can make changes.

* ### DELETE /items/delete/{}
##### Allows an authenticated user to delete an item they own from the platform. This endpoint requires the item ID in the request parameter and authorization, ensuring that only the owner can remove their item from the listing.