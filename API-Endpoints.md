### BaseURL: https://recominder-api.herokuapp.com/signup
#### Web Routes
---
* GET '/' will check the user's token and redirect to signup if they are unauthenticated, if they are authenticated it will redirect to '/home/:id'
* GET '/home/:id' Renders the user's custom homepage
* GET '/signup' Renders the signup page
* GET '/login' Renders the login page
* GET '/logout' Will clear the user's active token
* POST '/register' Will create a new user based on fields from the signup page.  Will return an error if the email is already in use.
* POST '/login' Will check user data supplied by login page against registered users, returning an error if not found and redirecting to '/home/:id' if login is successful.

#### Mobile Endpoints
---
* POST '/mobile-register' Will create new user based on request object data.  Will return an error if the email is already in use.  Will return a success message with the user's id on successful user creation.
* POST '/mobile-login' Will check user data supplied by request object against registered users, returning an error if not found and returning a success message with the user's id on successful login.
* POST '/mobile-data' Will accept JSON input of HealthKit data, storing it to the database and echoing the stored data back to client.