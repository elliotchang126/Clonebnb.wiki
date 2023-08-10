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
 - `GET /api/listings/:id` - returns an individual listing (show). Includes reservations/create reservation & reviews/create new review

## `reservations`
 - `GET /api/reservations` - returns all reservations for the current user
 - `POST /api/reservations` - create a new reservation
 - `GET /api/reservations/:id` - returns an individual reservation
 - `PATCH /api/reservations/:id` - update an existing reservation
 - `DELETE /api/reservations/:id` - removes an existing reservation for the current user

## `reviews`
 - `POST /api/reviews` - create a new review
 - `PATCH /api/reviews/:id` - updates an existing review
 - `DELETE /api/reviews/:id` - deletes an existing review

