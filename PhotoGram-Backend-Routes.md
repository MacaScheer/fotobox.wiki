# Backend Routes

## HTML
* GET / StaticPagesController#root

## API Endpoints
### users
* GET /api/users - returns the user information of displayed user photoPosts, user search feature, and followed users
* POST /api/users - sign up

### session
* POST /api/session - log in
* DELETE /api/session - log out
### photoPosts
* GET /api/photoPosts - returns relevant photoPosts (filtered by data/params)
* GET /api/photoPosts/:id - returns photoPost
* POST /api/photoPosts - creates a photoPost
* PATCH /api/photoPosts/:id - edit a photoPost
* DELETE /api/photoPosts/:id - remove a photoPost
### likes
* POST /api/photoPosts/:photoPost_id/likes - like a photoPost
* DELETE /api/photoPosts/:photoPost_id/likes - unlike a photoPost

### comments
* POST /api/photoPosts/:photoPost_id/comment - create a comment
* PATCH /api/photoPosts/:photoPost_id/comment/:id - edit a comment
* DELETE api/photoPosts/:photoPost_id/comment/:id - delete a comment