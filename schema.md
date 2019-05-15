**User:**

| column_name     | data type | details              |
|-----------------|-----------|----------------------|
| id              | int       | not_null primary key |
| email           | string    | not_null             |
| username        | string    | not_null             |
| password_digest | string    | not_null             |
| session_token   | string    | not_null             |
| friend_id       | int       | foreign_key          |
| timestamps      | date      |                      |


index on username unique: true,   index on friend_id


**Restaurants:**


| column_name     | data type | details              |
|-----------------|-----------|----------------------|
| id              | int       | not_null primary key |
| location        | string    | not_null             |
| name            | string    | not_null             |
| owner_id        | int       | not_null  foreign key|
| location        | string    | not_null             |
| image_thumbnail | string    |                      |
| opening_time    | time      | not_null             |
| closing_time    | time      | not_null             |
| website         | string    |                      |
| phone_number    | string    |                      | 
| timestamps      | date      |                      |


index owner_id


**Photos:**

| column_name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | int       | not_null primary key      |
| image_url       | string    | not_null                  |
| photoable       | references| polymorphic:true index: true |
| timestamps      | date      |                           |

polymorphic association with user and restaurant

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

index user_id, restaurant_id, title and body likely will be not null