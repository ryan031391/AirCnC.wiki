# HTML
* `GET /` `StaticPagesController#root`

# API Endpoints
## `users`
* `GET /api/users` - returns the user information of displayed chirps and for the User Search feature
* `POST /api/users` - sign up

## `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

## `houses`
* `GET /api/houses` - returns all houses
* `GET /api/houses/:id` - return a house with the id
* `POST /api/houses` - add a new house
* `PATCH /api/houses/:id` - update a house
* `DELETE /api/houses/:id` - remove a house

## `rental infos`
* `POST /api/rental_infos` - create a new rental
* `PATCH /api/rental_info/:id` - update a rental
* `DELETE /api/rental_info/:id` - cancel a rental

## `reviews`
* `POST /api/reviews` - create a new review
* `PATCH /api/reviews/:id` - update a review
* `DELETE /api/reviews/:id` - cancel a review