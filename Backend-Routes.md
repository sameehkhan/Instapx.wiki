## HTML
* `GET / StaticPagesController#root`
## API Endpoints
### `users`
* `GET /api/users - returns the user's feed upon login`
* `POST /api/users - sign up`
## `session`
* `POST /api/session - log in`
* `DELETE /api/session - log out`
### `Posts`
* `GET /api/posts - returns relevant posts (filtered by the feed)`
* `GET /api/posts/:id - returns post`
* `POST /api/posts - creates a post`
* `PATCH /api/posts/:id - edit a post caption`
* `DELETE /api/posts/:id - remove a post`
### `likes`
* `POST /api/posts/:post_id/likes - like a post`
* `DELETE /api/posts/:post_id/likes - unlike a post`