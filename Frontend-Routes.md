  * Root
    * App
      * NavBar
      * App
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
        PostIndex
           PostIndexItem
 
*       /users/:userId
        ProfileComponent

*       /posts/new
        PostForm

*       /posts/:postId
        PostShow
        Comments

*       /posts/:postId/comments/new
        PostCommentsForm