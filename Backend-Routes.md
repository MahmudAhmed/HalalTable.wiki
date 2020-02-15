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

* `GET /api/users/:user_id/reservations` - returns all reservations for a user
* `GET /api/users/:user_id/reservations/:id` - returns a reservation
* `POST /api/users/:user_id/reservations` - creates a reservation
* `PATCH /api/users/:user_id/reservations/:id` - updates a reservation
* `DELETE /api/users/:user_id/reservations/:id` - deletes a reservation

### reviews
***

* `GET /api/restaurants/:restaurant_id/reviews` - returns all reviews for a restaurant 
* `POST /api/restaurants/:restaurant_id/reviews` - creates a review
* `PATCH /api/restaurants/:restaurant_id/reviews/:id` - updates a review
* `DELETE /api/restaurants/:restaurant_id/reviews/:id` - deletes a review

### favorites
***

* `GET /api/users/:user_id/favorites` - returns all favorites for a restaurant 
* `POST /api/users/:user_id/favorites` - creates a favorite
* `DELETE /api/users/:user_id/favorites/:id` - deletes a favorite

### menu
***

* `GET /api/restaurants/:restaurant_id/menu` - returns all menu item for restaurant




