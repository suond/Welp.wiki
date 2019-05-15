**User:**

id, int, not null primary


email, string, not_null, unique


username, string, not_null


password_digest, string, not null


session_token, string, not null, unique


friend_id, int, foreign_key


has_many :photos, as => :photoable


timestamps


**Restaurants:**


name, string, not_null


id, int, not null primary key


owner_id, not_null, foreign_key index


location, string, not_null


image_thumbnail, string


open_time, time, not_null


closing_time, time, not_null


has_many :photos, as => :photoable


website, string


phone_number, string


timestamps


**Photos:**


image_url: string, not_null


photoable, references, polymorphic: true, index: true


timestamps


**Reviews:**


rating, int, not null


user_id, int, foreign key, index


restaurant_id, int, foreign_key, index


timestamp


title, string


body, string, 