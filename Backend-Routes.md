## HTML
***
* `GET / StaticPagesController#root`

## API Endpoints
***
### users
* `POST /api/users `- sign up

### session
***

* `POST /api/session` - log in
* `DELETE /api/session` - log out

### restaurant
***

* `GET /api/restaurants` - returns all restaurants
* `GET /api/restaurant/:id` - returns a restaurant

### reservations
***

* `GET /api/:user_id/reservations` - returns all reservations for a user
* `GET /api/:user_id/reservations/:id` - returns a reservation
* `POST /api/:user_id/reservations` - creates a reservation
* `PATCH /api/:user_id/reservations/:id` - updates a reservation
* `DELETE /api/:user_id/reservations/:id` - deletes a reservation

### reviews
***

* `GET /api/:restaurant_id/reviews` - returns all reviews for a restaurant 
* `POST /api/:restaurant_id/reviews` - creates a review
* `PATCH /api/:restaurant_id/reviews/:id` - updates a review
* `DELETE /api/:restaurant_id/reviews/:id` - deletes a review



