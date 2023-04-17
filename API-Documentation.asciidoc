API Documentation
This is an API for a user account system with basic CRUD functionality, built using Node.js, Express.js, and MongoDB.

Endpoints
/account/create/:name/:email/:password
This endpoint creates a new user account.

GET method.
Parameters:
name: the name of the user.
email: the email of the user.
password: the password of the user.
Returns:
If an account with the same email already exists, returns the message "Account already exists".
If the account is successfully created, returns the account object.
/account/login/:email/:password
This endpoint logs in a user and creates a JWT token.

GET method.
Parameters:
email: the email of the user.
password: the password of the user.
Returns:
If the email and password are valid, returns a JSON object with the status ok and the token.
If the password is incorrect, returns the message "Login failed: wrong password".
If the account is not found, returns the message "Login failed: account not found".
/account/find
This endpoint finds a user account using the token.

GET method.
Headers:
x-access-token: the JWT token.
Returns:
If the token is valid, returns the account object.
If the token is invalid, returns a JSON object with the status error and the error message.
/account/findOne
This endpoint finds a user account by email, as an alternative to /account/find.

GET method.
Headers:
x-access-token: the JWT token.
Returns:
If the token is valid, returns the account object.
If the token is invalid, returns a JSON object with the status error and the error message.
/account/update/:amount
This endpoint updates the balance of a user account.

GET method.
Headers:
x-access-token: the JWT token.
Parameters:
amount: the amount to deposit (positive number) or withdraw (negative number).
Returns:
If the token is valid and the balance is updated, returns a JSON object with the status ok and the response object.
If the token is invalid, returns a JSON object with the status error and the error message.
/account/all
This endpoint retrieves all the user accounts.

GET method.
Headers:
x-access-token: the JWT token.
Returns:
If the token is valid and the email is found, returns an array of all the account objects.
If the token is invalid, returns a JSON object with the status error and the error message.
/*
This is a wildcard endpoint that serves the static files from the build directory for the production environment.

Returns: the index.html file from the client/build directory.
Dependencies
The following dependencies are required to run the API:

path: a Node.js module for working with file and directory paths.
express: a Node.js web application framework for building APIs.
cors: a Node.js package for enabling Cross-Origin Resource Sharing (CORS).
jsonwebtoken: a Node.js package for generating and verifying JSON Web Tokens (JWT).
bcryptjs: a Node.js package for encrypting and decrypting passwords.
dal.js: a data access layer module that handles the database operations.