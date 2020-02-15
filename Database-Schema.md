Welcome to the open-tables wiki!

## Users Table

|  column_name | data_type  | details  |
|---|---|---|
| id  | integer  |  not null, primary key |
|  email |  string | not null, index, unique  |
|  first_name |  string |  not null |
|  last_name | string  | not null  |
| primary_location  | integer |  not null, between 0 and 10 |
| password_digest  | string  |  not null |
|  session_token |  string | not null, index, unique  |
|  created_at | datetime  | not null  |
| updated_at  | datetime |  not null |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true


## Restaurants Table

|  column_name | data_type  | details  |
|---|---|---|
| id  | integer  |  not null, primary key |
| name  | string  |  not null |
| phone_number  |  string |  not null, length == 10   |
| street_address |  string |  not null, unique, index  |
| city  |  string |  not null |
| state  | string  |  not null |
|  zip | string  |  not null |
|  website | string  |  not null  |
| description  |  text |  not null  |
| open_time  | time  |  not null  |
| close_time  |  time |  not null  |
| price_range  |  integer |  not null  |
| capacity  |  integer |  not null  |
| cuisines  |  string |  not null  |
| owner_id  |  integer |  not null, foreign_key, index  |
|  created_at | datetime  | not null  |
| updated_at  | datetime |  not null |

* Index on street_address, unique
* Index on owner_id, points to primary key id in users table

## Reservations Table

|  column_name | data_type  | details  |
|---|---|---|
| id  | integer  |  not null, primary key |
| restaurant_id | integer  | not null, indexed, foreign_key   |
| user_id  | integer  |  not null, indexed, foreign_key  |
|  party_size |  integer | not null  |
|  date |  date | not null  |
|  time |  time | not null  |
|  created_at | datetime  | not null  |
| updated_at  | datetime |  not null |


## Reviews Table
|  column_name | data_type  | details  |
|---|---|---|
| id  | integer  |  not null, primary key |
| restaurant_id | integer  | not null, indexed, foreign_key   |
| user_id  | integer  |  not null, indexed, foreign_key  |
|  overall |  integer | not null,  between 0 and 5  |
|  food |  integer | not null,  between 0 and 5  |
|  service |  integer | not null,  between 0 and 5  |
| ambiance |  integer | not null,  between 0 and 5  |
| body  |  text |  not null  |
|  created_at | datetime  | not null  |
| updated_at  | datetime |  not null |

* Index on restaurant_id, points to primary key id in restaurants table
* Index on user_id, points to primary key id in users table


## Favorites Table

|  column_name | data_type  | details  |
|---|---|---|
| id  | integer  |  not null, primary key |
| restaurunts_id  | integer |  not null |
| user_id  | integer  |  not null |
|  created_at | datetime  | not null  |
| updated_at  | datetime |  not null |

* Joins table for users favorites restaurants, unique scope

## Menu's Table

|  column_name | data_type  | details  |
|---|---|---|
| id  | integer  |  not null, primary key |
| restaurunts_id  | integer |  not null, unique |
| item_1  | string  |  not null |
| item_2  | string  |  not null |
| item_3  | string  | 
| item_4  | string  | 
| item_5  | string  | 
| item_6  | string  | 
|  created_at | datetime  | not null  |
| updated_at  | datetime |  not null |

* Joins table for restaurants menu, each restaurant can have one menu. && at least 2 items in it.  
