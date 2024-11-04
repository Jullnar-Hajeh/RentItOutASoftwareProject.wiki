# PDFKit for Invoice Generation
The project utilizes the **PDFKit library** to _create invoices in PDF format_.

### Function: `createInvoice(invoice, invoicePath)`
This function generates a PDF invoice based on the provided invoice details and saves it to the specified path. It formats the invoice with a company logo, date, customer information, item descriptions, and a thank-you note.
![invoice-example](invoice-10.pdf)

Nodemailer for Email Notifications
Nodemailer is used for sending email notifications to item owners regarding the rental status.

Function: sendEmailNotification(ownerEmail, itemName, renterName, isReturned)
This function sends an email notification to the item's owner, informing them whether the rented item has been returned or not. It uses Gmail as the email service provider and requires the owner's email address, the item name, the renter's name, and a flag indicating if the item was returned.
Node-Cron for Scheduled Tasks
Node-Cron is used to set up scheduled tasks for checking overdue rentals.

Schedule: Runs every minute
This cron job queries the database for items that have not been returned by their due date. For each overdue rental found, it sends an email notification to the item owner using the sendEmailNotification function.
PayPal SDK for Payment Processing
The project integrates the PayPal Checkout SDK to handle transactions.

Client Configuration: const { client } = require('../paypalConfig')
This configuration allows the application to connect to the PayPal API for creating and managing payments.
Axios for HTTP Requests
Axios is used to make HTTP requests to external APIs.

Usage: The project utilizes Axios to facilitate communication with other APIs, handling data retrieval and submission as needed.
Bcrypt for Password Hashing
Bcrypt is employed for hashing user passwords before storing them in the database.

Usage: The project uses Bcrypt to enhance security by ensuring that user passwords are securely hashed, protecting sensitive information.
JSON Web Token (JWT) for Authentication
JWT is used for handling authentication within the application.

Usage: The project employs JWT to manage user sessions, allowing secure transmission of information between the server and clients.