This project utilizes several middleware functions to enhance security and access control for protected routes. **Middleware included in this project**:
* Admin Middleware
* Authentication Middleware
* User Role Middleware
## Overview
Middleware in this project is used to ensure secure and restricted access based on user _authentication_ and _role-based permissions_. By applying the middleware functions to various routes, we can enforce that only authenticated users with specific roles can access protected resources and perform specific actions.
***
## Admin Middleware
The Admin Middleware `AdminMiddleware.js` restricts access to specific routes, allowing only users with the "**Admin**" role to proceed. This ensures that sensitive operations__ or _administrative features_ are only accessible by **authorized administrators**.
### **Features**
* Checks the user role in the request.
* Grants access if the user's role is "Admin."
* Denies access if the user's role is not "Admin," responding with a 403 Forbidden status.
## Authentication Middleware
The Authentication Middleware `AuthMiddleware.js` manages JSON Web Token _(JWT) authentication_, ensuring that _only logged-in users_ can access certain routes. This middleware checks for a valid JWT in the request header, verifies its authenticity, and adds the user data to the request object if the token is valid.
### **Features**
* Validates the presence of a JWT in the Authorization header.
* Verifies the token's authenticity with a predefined secret key (JWT_SECRET).
* Decodes the token and attaches user information to req.user.
* Denies access if the token is missing, invalid, or expired.
## Role Middleware
The Role Middleware `RoleMiddleware.js` enforces role-based access control by checking if a user has one of the permitted roles for a route. This middleware requires the authentication middleware (AuthMiddleware.js) and checks the user's role from the JWT payload.
### **Features**
* Validates user roles based on allowed roles specified when applying the middleware.
* Denies access with a 403 Forbidden status if the user does not have the required role.
* Supports flexible role settings per route by accepting an array of allowed roles.

