### `HTML`

* `GET / StaticPagesController#root`

### `API Endpoints`
#### `users`
* `GET /api/users/:id` - for current user's information
* `POST /api/users` - sign up
* `GET /api/users` - users' info relevant to current newsfeed
* `PATCH /api/users/:id` - edit detailed user info
#### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
#### `posts`
* `GET /api/posts`
* `POST /api/posts`
* `PATCH /api/posts/:id`
* `DELETE /api/posts/:id`
#### `likes`
* `POST /api/posts/:post_id/likes`
* `DELETE /api/posts/:post_id/likes`
#### `friend_requests`
* `POST /api/friend_requests`
* `DELETE /api/friend_requests/:id` - triggered upon accepting or declining friend request
#### `comments`
* `POST /api/posts/:post_id/comments`
* `DELETE /api/comments/:comment_id`
* `PATCH /api/comments/:comment_id`

