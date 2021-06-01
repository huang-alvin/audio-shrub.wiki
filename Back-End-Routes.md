# Users
* POST /api/auth/sign-up

# Session
* GET /api/auth/login
* GET /api/auth/logout

# Music Posts
* GET  /api/user/:userId/music-posts/:musicPostId
* POST /api/user/:userId/music-posts
* PUT  /api/user/:userId/music-posts/:musicPostId

# Merch
* GET    /api/user/:userId/merch/:merchId
* POST   /api/user/:userId/merch
* PUT    /api/user/:userId/merch/:merchId
* DELETE /api/user/:userId/merch/:merchId

# Comments
* GET    /api/user/:userId/merch/:merchId
* POST   /api/user/:userId/comment
* PUT    /api/user/:userId/comment/:commentId
* DELETE /api/user/:userId/comment/:commentId

# Like
* GET    /api/user/:userId/like/:likeId
* POST   /api/user/:userId/like
* DELETE /api/user/:userId/like/:likeId

# Blog
* GET    /api/user/:userId/blog/:blogId
* POST   /api/user/:userId/blog
* PUT    /api/user/:userId/blog/:blogId
* DELETE /api/user/:userId/blog/:blogId