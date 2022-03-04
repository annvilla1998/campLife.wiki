### Users

* An unregistered user can signup for an account with the signup link 
  * POST /signup
* A registered user can login with the login link
  * POST /login
* A logged in user can logout
  * POST /logout
* When the user is logged in, the user is redirected to their profile page where they can view their bookings and reviews
  * GET /api/users/userId