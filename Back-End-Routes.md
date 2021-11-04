These are the back end routes that will be implemented using the [Rails router](https://guides.rubyonrails.org/routing.html).

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users` - return users
* `POST /api/users` - sign up
* `PATCH /api/users` - edit user profile
* `DELETE/api/users` - delete user account

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `artworks`
* `GET /api/artworks` - return relevant artworks (filtered by data/params)
* `GET /api/artworks/:id` - return an artwork 

### `saved_artworks`
* `GET /api/saved_artworks` - return saved artworks
* `POST /api/saved_artworks` - save an artwork
* `DELETE /api/saved_artworks/:id` - unsave an artwork

### `collections`
* `GET /api/collections` - return relevant collections (filtered by data/params)
* `GET /api/collections/:id` - return a collection
* `POST /api/collections` - create a collection
* `PATCH /api/collections/:id` - edit a collection
* `DELETE /api/collections/:id` - delete a collection

### `likes`
* `POST /api/likes` - like a collection
* `DELETE /api/likes/:id` - unlike a collection

### `comments`
* `POST /api/comments` - create a comment on a collection
* `PATCH /api/comments` - edit a comment on a collection
* `DELETE /api/comments/:id` - delete a comment on a collection