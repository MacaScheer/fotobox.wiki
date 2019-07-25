  * Root
    * NavBar
    * (main component)
    * Footer
* 
Following routes are defined in App, and render components between NavBar and Footer:
*       /
        Splash page

*       /login
        SessionForm

*       /signup
        SessionForm

*       /feed
        PhotoPostIndex
 
*       /users/:userId
        ProfileComponent
        PhotoPostIndex
           PhotoPostIndexItem

*       /photoPosts/new
        PhotoPostForm

*       /photoPosts/:postId
        PhotoPostShow

*       /photoPosts/:postId/edit
        PhotoPostEdit

*       /photoPosts/:postId/comments
        PhotoPostCommentsIndex

*       /photoPosts/:postId/comments/new
        PhotoPostCommentsForm