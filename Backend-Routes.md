## HTML

* `GET /` `StaticPagesController`

## API Endpoints

### `Users`
* `GET /api/users/` - retrieves all users for the search feature to look for user
* `GET /api/users/:id` - returns the user information of displayed activity, following activity, and followers
* `POST /api/users` - sign up

### `Session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out 

### `Burgers`
* `GET /api/burgers` - returns relevant burger post that the user is following/retrieves all burgers for search feature
* `GET /api/burgers/:id` - returns specific burger 
* `POST /api/burgers` - creates a burger post
* `PATCH /api/burgers/:id` - edits a burger post
* `DELETE /api/burgers/:id` - deletes a burger post


### `Restaurants`
* `GET /api/restaurants` - gets all restaurants when needed
* `GET /api/restaurants/:id` - returns specific restaurant





# BONUS

### `Comments`
* `GET /api/burgers/:burger_id/comments` - retrieves all comments for specific burger
* `POST /api/burgers/:burger_id/comments` - post comment on specific burger
* `PATCH /api/burgers/:burger_id/comments/:id` - edit comment on specific burger
* `DELETE /api/burgers/:burger_id/comments/:id` - delete comment on specific burger

### `Likes`
* `POST /api/burgers/:burger_id/likes` - add a like
* `DELETE /api/burgers/:burger_id/likes` - remove a like

NOTE: like does not include a `GET` route because I will have these routes render the `api/burgers/show.json.jbuilder View` [Sample State](https://github.com/jonathan-dwight/FlavorCheck/wiki/Sample-State)


