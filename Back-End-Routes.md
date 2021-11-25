These are the back end routes that will be implemented using the [Rails router](https://guides.rubyonrails.org/routing.html).

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users` - return users
* `GET /api/users/:id` - return user
* `POST /api/users` - sign up
* `PUT/PATCH /api/users` - edit user profile
* `DELETE/api/users` - delete user account

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `artworks`
* `GET /api/artworks` - return relevant artworks (filtered by data/params)
* `GET /api/artworks/search` - return relevant artworks based on search query (`?q=cats`)
* `GET /api/artworks/:id` - return an artwork 

### `saved_artworks`
* `GET /api/saved_artworks` - return saved artworks
* `POST /api/saved_artworks` - save an artwork
* `DELETE /api/saved_artworks/:id` - unsave an artwork

### `collections`
* `GET /api/collections` - return relevant collections (filtered by data/params)
* `GET /api/collections/:id` - return a collection
* `POST /api/collections` - create a collection
* `PUT/PATCH /api/collections/:id` - edit a collection
* `DELETE /api/collections/:id` - delete a collection

### `collection_likes`
* `POST /api/collection_likes` - like a collection
* `DELETE /api/collection_likes/:id` - unlike a collection

### `collection_comments`
* `POST /api/collection_comments` - create a comment on a collection
* `PUT/PATCH /api/collection_comments` - edit a comment on a collection
* `DELETE /api/collection_comments/:id` - delete a comment on a collection