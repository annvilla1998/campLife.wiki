## Users

* An unregistered user can signup for an account with the signup link 
  * POST /signup
* A registered user can login with the login link
  * POST /login
* A logged in user can logout
  * POST /logout
* When the user is logged in, the user is redirected to their profile page where they can view their bookings and reviews
  * GET /api/users/userId
* View all bookings made by a user in the user profile
  * GET /api/users/userId/trips

## Spots and Reviews

### Spots
* View all spots
  * GET /api/spots
* View one spot details
  * GET /api/spots/:spotId
* Host a spot 
  * POST /api/spots
* Edit a spot
  * PATCH /api/spots/:spotId
* Delete a spot
  * DELETE /api/spots/:spotId

### Reviews
* View all reviews for a specific spot
  * GET /api/spots/:spotId/reviews
* Post a new review
  * POST /api/spots/:spotId/reviews
* Edit an existing review if the user is the owner
  * PATCH /api/spots/:spotId/reviews/:reviewId
* Delete an existing review if the user is the owner
  * DELETE /api/spots/:spotId/reviews/:reviewId

## Trips
* Get booking form
  * GET /api/spots/:spotId/trips
* Book a spot
  * POST /api/spots/:spotId/trips
* Cancel a booking 
  * DELETE /api/spots/:spotId/tripId