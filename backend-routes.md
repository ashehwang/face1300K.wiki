### HTML

* GET / StaticPagesController#root

### API Endpoints
#### users
* GET /api/users 
* POST /api/users - sign up
#### session
* POST /api/session - log in
* DELETE /api/session - log out
#### posts
* GET /api/posts 
* GET /api/posts/:id 
* POST /api/posts
* PATCH /api/posts/:id
* DELETE /api/posts/:id
#### likes
* POST /api/posts/:post_id/likes - like a chirp
* DELETE /api/posts/:post_id/likes - unlike a chirp
