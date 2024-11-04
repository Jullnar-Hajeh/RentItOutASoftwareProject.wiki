The rental management feature in the RentItOut project allows users to initiate and manage rental transactions for various items. Users can create rental requests for items, which can then be approved or declined by the item owner. The system tracks the status of each rental, including active, pending, or returned rentals. Additionally, users can extend rental durations and report any damage to rented items.


**# API Endpoints**

***

## * POST /rental/request
Allows an authenticated user to submit a rental request for a specific item. The request includes item details, rental dates, and total cost.

## * GET /rental/requestAsrenter
Retrieves a list of rental requests made by the authenticated user, showing their current rental status.

* ## GET /rental/requestAsOwner
Fetches all rental requests for items owned by the authenticated user, allowing them to see who wants to rent their items.

## * POST /rental/ /approveDeclineRequest:
Enables the owner of the item to approve or decline rental requests, helping manage their rental transactions.

## * POST /rental/ ReturnItem
Processes the return of a rented item. It checks if the return is late and calculates any applicable late fees.

## * GET /rental/rented-items
Retrieves a list of items currently rented by the authenticated user, providing an overview of their ongoing rentals.

## * POST /rental /report-damage
Submits a report for damage to a rented item, linking the report to the rental and item details.
