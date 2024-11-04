# Authentication and Authorization System Wiki
#### This documentation provides an overview of the authentication and authorization system implemented in the "RentItOutASoftwareProject." The system handles user authentication, user signup, and user signin functionalities using JSON Web Tokens (JWT).

# Authentication Requests
### 1.POST /signup

* Purpose: 
    Allows new users to sign up.
* Controller Function: 
    signup in authController.js.
* Requirements: 
    Request body must contain name, email, password, and telephone.
* Functionality:
    Checks if all required fields are filled, Verifies if the user already exists in the database, Fetches the user’s location based on IP address (optional), Hashes the password and stores user details in the database, Responds with a success message and the user's location (if retrieved).
### 2.POST /signin

* Purpose:
    Allows existing users to sign in.
* Controller Function: 
    signin in authController.js.
* Requirements: 
    Requires email and password in the request body.
* Functionality:
    Checks if both email and password are provided, Verifies user credentials against the database, If the password matches, generates a JWT token valid for 1 hour, Responds with a success message and the token.

# Auth Controller (authController.js)
#### The controller manages user authentication as follows:

### 1.signup:

* Validates required fields.
* Checks if the user already exists in the database.
* Fetches location information based on the user’s IP address.
* Hashes the password and stores user information in the database.
* Responds with a success message and the user’s location.
### 2.signin:

* Verifies the user’s email and password.
* If successful, generates a JWT for session management.
* Responds with a token and a success message.
# JWT (JSON Web Tokens)
#### JWTs are used to handle session management. After signing in, the user receives a token, which they must include in subsequent requests to authorize actions within the application.
