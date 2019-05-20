**User:**

| column_name     | data type | details              |
|-----------------|-----------|----------------------|
| id              | int       | not_null primary key |
| email           | string    | not_null             |
| username        | string    | not_null             |
| password_digest | string    | not_null             |
| session_token   | string    | not_null             |
| timestamps      | date      |                      |


index on username unique: true  


**Restaurants:**


| column_name     | data type | details              |
|-----------------|-----------|----------------------|
| id              | int       | not_null primary key |
| location_id     | int       | not_null foreign_key |
| name            | string    | not_null             |
| owner_id        | int       | not_null  foreign key|
| location        | string    | not_null             |
| image_thumbnail | string    |                      |
| opening_time    | time      | not_null             |
| closing_time    | time      | not_null             |
| website         | string    |                      |
| phone_number    | string    |                      | 
| timestamps      | date      |                      |

index owner_id, location_id

**Location**


| column_name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | int       | not_null primary key      |
| restaurant_id   | int       | not_null foreign_key      |
| lng             | float     | not_null                  |
| lat             | float     | not_null                  |
| timestamps      | date      |                           |


**Friends:**

| column_name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | int       | not_null primary key      |
| user_id         | int       | not_null foreign_key      |
| friend_id       | int       | not_null foreign_key      |
| timestamps      | date      |                           |

* index user_id, friend_id 
* [user_id, friend_id] unique: true
* join table between user and another user

**Reviews:**


| column_name     | data type | details              |
|-----------------|-----------|----------------------|
| id              | int       | not_null primary key |
| rating          | int       | not_null             |
| user_id         | int       | not_null foreign_key |
| restaurant_id   | int       | not_null foreign_key |
| title           | string    |                      |
| body            | string    |                      |
| timestamps      | date      |                      |

index user_id, restaurant_id

debating on requiring title and body to be required