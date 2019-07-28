## HTML
* GET / StaticPagesController#root

## API Endpoints
### users
* GET /api/users - returns the user information of displayed user posts, user search feature, and followed users
* POST /api/users - sign up

### session
* POST /api/session - log in
* DELETE /api/session - log out
### posts
* GET /api/posts - returns relevant posts (filtered by data/params)
* GET /api/posts/:id - returns post
* POST /api/posts - creates a post
* PATCH /api/posts/:id - edit caption of post
* DELETE /api/posts/:id - remove a post
### likes
* POST /api/posts/:post_id/likes - like a post
* DELETE /api/posts/:post_id/likes - unlike a post

### comments
* POST /api/posts/:post_id/comment - create a comment
* DELETE api/posts/:post_id/comment/:id - delete a comment