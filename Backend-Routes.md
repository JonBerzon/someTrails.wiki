#HTML Endpoint
+ `Get / StaticPagesController#root`

# API Endpoints

## `users`
+ `GET /api/users/:id` - returns single user info i.e. name and bio
+ `POST /api/users` - signs up a new user
+ `PATCH /api/users/:id` - edit user profile

## `session`
+ `POST /api/session` - logs user in
+ `DELETE /api/session` - logs user out

## `hikes`
+ `GET /api/parks/:id/hikes` - gets all hikes from a specific park *TALK ABOUT THIS WITH EVAN*
+ `GET /api/hikes/:id` - gets info on a specific hike

## `parks`
+ `GET /api/parks/:id` - gets info on a specific park

<!---
## `reviews` 
+ `GET /api/hikes/reviews` - get all reviews for a specific hike
+ `POST /api/reviews` - makes a new review
+ `PATCH /api/reviews` - edits a review
+ `DELETE /api/reviews` - deletes a review

## `photos`
+ `GET /api/users/photos` - gets all photos from a specific user
+ `GET /api/hikes/photos` - gets all photos for a specific hike
+ `POST /api/photos` - add a photo
+ `DELETE /api/photos/:id` - delete a photo
--->