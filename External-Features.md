# PDFKit for Invoice Generation
The project utilizes the **PDFKit library** to _create invoices in PDF format_.

### Function: `createInvoice(invoice, invoicePath)`
This function generates a PDF invoice based on the provided invoice details and saves it to the specified path. It formats the invoice with a company logo, date, customer information, item descriptions, and a thank-you note.

[Invoice Example](https://github.com/Jullnar-Hajeh/RentItOutASoftwareProject/tree/master/invoice-10.pdf)

# Nodemailer for Email Notifications
**Nodemailer** is used for _sending email notifications_ to item owners regarding the rental status.

### Function: `sendEmailNotification(ownerEmail, itemName, renterName, isReturned)`
This function sends an email notification to the item's owner, informing them _whether the rented item has been returned or not_. It uses **Gmail** as the email service provider and requires the owner's email address, the item name, the renter's name, and a flag indicating if the item was returned.

# Node-Cron for Scheduled Tasks
Node-Cron is used to set up scheduled tasks for _checking overdue rentals_.

**Schedule: Runs every minute**
This cron job queries the database for _items that have not been returned by their due date_. For each overdue rental found, it _sends an email notification_ to the item owner using the `sendEmailNotification` function.

# PayPal SDK for Payment Processing
The project integrates the **PayPal Checkout SDK** to _handle transactions_.

**Client Configuration: `const { client } = require('../paypalConfig')`**
This configuration _allows the application to connect to the PayPal API_ for _creating and managing payments_.

# Axios for HTTP Requests
Axios is used to _make HTTP requests to external APIs_.

**Usage:** The project utilizes Axios to facilitate communication with other APIs, handling data retrieval and submission as needed.

# OpenCage Geocoding API for Location Data
The project integrates the **OpenCage Geocoding API** to _determine a city name based on latitude and longitude coordinates_. This API allows the application to **convert** _geographical coordinates_ into _readable location information_, helping users _identify nearby items_ or _calculate delivery distances and costs_.

**Helper Function: `getCityFromCoordinates(latitude, longitude)`**
This asynchronous function takes in **latitude** and **longitude** values and uses the **OpenCage Geocoding API** to _fetch the corresponding city name_. It sends a `GET request` to the **OpenCage API** using **Axios** with the _provided coordinates_ , _retrieves the location data_, and _returns the city name_ or _‘Unknown’_ if the city cannot be determined.

**Distance and Delivery Cost Calculations** :
The project includes helper functions to calculate the distance between two geographic points and to estimate delivery costs based on that distance. These functions support the platform’s pricing model by dynamically adjusting delivery fees based on the renter’s distance from the item location.

**Function: `calculateDistance(lat1, lon1, lat2, lon2)`**
This function _calculates the distance_ in kilometers _between two sets of coordinates_ using the Haversine formula, an efficient way to determine great-circle distances. It supports the platform by calculating the _travel distance between the item owner and the renter_.

**Function: `calculateDeliveryCost(distance)`**
This function _sets the delivery fee based on the calculated distance_, with a _flat rate for distances under 20 km_ and an _incremental rate of 20 units per additional 20 km_. This helps provide renters with a fair delivery cost based on their proximity to the item.

# Bcrypt for Password Hashing
Bcrypt is employed for _hashing user passwords before storing them in the database_.

**Usage:** The project uses Bcrypt to enhance security by ensuring that user passwords are securely hashed, protecting sensitive information.

