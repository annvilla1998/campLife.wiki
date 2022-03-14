# /
## Home Page
  - GET `/`

# /user
## Signup
Displays a signup form.
  - GET `/signup`
  - POST `/signup`

# /sites
## Sites
Displays a list of campsites in the database and created by users. 
  - GET `/sites`
  - POST `/sites`

# /sites/:id
## Site Detail Page
Displays a site's description and list of reviews as well as edit and delete options if you are the host of that site. Option to post a review is available if the user is signed in.
  - GET `/sites/:id`
  - PATCH `/sites/:id/edit`
  - DELETE `/sites/:id`
  - GET `/sites/reviews`
  - POST `/sites/reviews`
  - DELETE `/sites/reviews/:id/delete`

# /review/:id
## Review Post Page
Displays a form to post a new review or edit an existing review.
  - GET `/reviews/:id`
  - PATCH `/reviews/:id/edit`
