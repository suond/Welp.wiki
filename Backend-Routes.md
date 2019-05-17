## Backend Routes planned

### restaurants
- `get /` or `/restaurants` - return all restaurants listed in the database and displays them.
- `get /restaurants/id` or `/restaurant/restaurant_name` - display more detail information for a particular restaurant
- `post /restaurants/` the route to create a restaurant/ display errors if there was a problem creating one
- `get /restaurants/:id/edit` display the edit for a particular restaurant
- `patch /restaurants/:id` updates an edited restaurant
- `delete /restaurants/:id` business is out of business
### users
- `post /api/users` creates the users or displays errors if there were issues signing in
###session
- `post api/session` logins the user
- `delete api/session` logout the user

###Reviews
- `post /api/reviews` create a review
- `patch /api/reviews/:id` edit a review
- `delete /api/reviews/:id` delete a review
