HTML
* GET / StaticPagesController#root
API Endpoints

Users
* GET /api/users - returns user index used for searching channels(user profiles)
* GET /api/users/:id - returns user information
* POST /api/users - sign up

Session
* POST /api/session - log in
* DELETE /api/session - log out

Videos
* GET /api/videos- returns relevant videos (filtered by data/params)
* GET /api/videos/:id - returns a video
* POST /api/videos- creates a video
* PATCH /api/videos/:id - edit a video
* DELETE /api/videos/:id - remove a video

Likes
* POST /api/videos/:video_id/likes - like a chirp
* DELETE /api/videos/:video_id/likes - unlike a chirp

Comments
* GET /api/videos/:video_id/comments- returns comments of a video
* GET /api/videos/:video_id/comments/:comment_id - returns a video
* POST /api/videos/:video_id/comments- creates a comment
* PATCH /api/videos/:video_id/comments/:comment_id - edit a comment
* DELETE /api/videos/:video_id/comments/:comment_id - remove a comment

Replies(to comments)
* GET /api/videos/:video_id/comments/:comment_id/replies- returns replies to comments of a video
* GET /api/videos/:video_id/comments/:comment_id/replies/:reply_id - returns a video
* POST /api/videos/:video_id/comments/:comment_id/replies- creates a reply
* PATCH /api/videos/:video_id/comments/:comment_id/replies/:reply_id - edit a reply
* DELETE /api/videos/:video_id/comments/:comment_id/replies/:reply_id - remove a reply


