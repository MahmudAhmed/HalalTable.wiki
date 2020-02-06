Our components are organized as follows:

* `Root`
    * `App`
         * `NavBar `                
         * (main component goes here)
         * `Footer`
* `/`
    * `SearchForm` / Splash Page
    * `PopularResaturantIndex`
       * `PopularResaurantItem`
    * `TopCusinesIndex`
       * `TopCusinesItem`

* `/restaurants` -> search page
    * `SearchForm`
    * `SearchFilterIndex`
       * `SearchFilterItem`
    * `RestaurantsIndex`
       * `RestaurantsItem`

* `/restaurants/:restaurant_id` -> show page
    * `NavIndex`
       * `NavItem`
    * `RestaurantDetails`
       * `RestaurantMap`
    * `ReservationForm`
    * `RestaurantReviewIndex`
       * `RestaurantReviewIndexItem`
       * `AddReviewForm`

* `/users/:user_id` -> profile page
    * `ProfileNavIndex`
       * `ProfileNavItem`
           * `ReservationIndex`
           * `FavoriteRestaurants`
           * `UpdateUserInfo` -> account details
    * `UpcomingReservationIndex`
       * `UpcomingReservationItem`
    * `ReservationHistory`
    * `ReservationHistoryIndex`
       * `ReservationHistoryItem`



