* Root
   * App
      * NavBar
      * Navigationcomponents(create a video, redirect to profile, etc.)
      * (main component)
      * Sidebar

Everything under this line will be rendered in the main component depending on the path. 
* /
   * VideoIndex
* /login
   * SessionForm
* /signup
   * SessionForm
* /users/:userId
   * ProfileComponent
   * UserVideoIndex(users own videos)
   * Navigation components(home, playlists, etc.)
* /videos/new
   * VideoForm
* /videos/:videoId
   * VideoShow
   * LikesComponent
   * CommentsComponent
   * RepliesComponent
* /videos/:videoId/edit
   * VideoForm
* /videos/:videoId/comments/new
   * CommentForm
* /videos/:videoId/comments/:commentId/edit
   * CommentForm
* /videos/:videoId/comments/:commentID/reply/new (replies to comments of a video)
   * ReplyForm
* /videos/:videoId/comments/:commentId/reply/:replyId/edit
   * ReplyForm