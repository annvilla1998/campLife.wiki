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

## Sites and Reviews

### Sites
* View all sites
  * GET /api/sites
* View one spot details
  * GET /api/sites/:siteId
* Host a spot 
  * POST /api/sites
* Edit a spot
  * PATCH /api/sites/:siteId
* Delete a site
  * DELETE /api/sites/:siteId

### Reviews
* View all reviews for a specific site
  * GET /api/sites/:siteId/reviews
* Post a new review
  * POST /api/sites/:siteId/reviews
* Edit an existing review if the user is the owner
  * PATCH /api/sites/:siteId/reviews/:reviewId
* Delete an existing review if the user is the owner
  * DELETE /api/sites/:siteId/reviews/:reviewId

## Trips
* Get booking form
  * GET /api/sites/:siteId/trips
* Book a site
  * POST /api/sites/:siteId/trips
* Cancel a booking 
  * DELETE /api/sites/:siteId/tripId