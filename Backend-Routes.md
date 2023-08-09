# HTML
 - `GET /StaticPagesController#FrontendIndex`

# API Endpoints
## `users`
 - `GET /api/users/:id` - gets the current user's information
 - `POST /api/users` - create a new user

## `session`
 - `GET /api/session` - restore session
 - `POST /api/session` - log in
 - `DELETE /api/session` - log out

## `listings`
 - `GET /api/listings` - returns all listings (index)
 - `GET /api/listings/:id` - returns an individual listing (show)

## `reservations`
 - `POST /api/listings/:listing_id/reservations` - create a new reservation
 - `GET /api/reservations` - returns all reservations for the current user
 - `GET /api/reservations/:id` - returns an individual reservation
 - `PATCH /api/reservations/:id` - update an existing reservation
 - `DELETE /api/reservations/:id` - removes an existing reservation for the current user

## `reviews`
 - `GET /api/listings/:id/reviews` - returns all reviews for an individual listing
 - `POST /api/listing/:id/reviews` - creates a new review for an individual listing
 - `GET /api/reviews/:id` - returns an individual review
 - `PATCH /api/reviews/:id` - updates an existing review
 - `DELETE /api/reviews/:id` - deletes an existing review

