
* AuthRoutes - when not logged in, render both, root "/"
     - LoginContainer 
     - SignUpContainer 

* ProtectedRoutes - when logged in 
       * Header
           - SearchBar
           - User Profile (link to /user/:userId) / Messenger / Notifications(for friend requests) 
       * Main
           - CreatePostFormContainer
           - PostsIndexContainer 
               - button to like
               - CreateCommentContainer
* Route /user/:userId (user profile page)
     - CreatePostFormContainer
     - has button to EditPostFormContainer ?

