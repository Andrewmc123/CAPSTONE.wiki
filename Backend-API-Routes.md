## User Routes
- Get or edit user data.

- GET /api/users — Get all users

- GET /api/users/<int:user_id> — Get one user

- PUT /api/users/<int:user_id> — Update user profile

- DELETE /api/users/<int:user_id> — Delete user

 ## Post Routes
- Create, read, update, delete posts.

- GET /api/posts — Get all posts

- GET /api/posts/<int:post_id> — Get single post

- POST /api/posts — Create a post

- PUT /api/posts/<int:post_id> — Edit a post

- DELETE /api/posts/<int:post_id> — Delete a post

## Comment Routes
- Manage comments on posts.

- GET /api/posts/<int:post_id>/comments — Get all comments for a post

- POST /api/posts/<int:post_id>/comments — Add comment to post

- PUT /api/comments/<int:comment_id> — Edit a comment

- DELETE /api/comments/<int:comment_id> — Delete a comment

 ## Like Routes
- Handle likes on posts.

- POST /api/posts/<int:post_id>/likes — Like a post

- DELETE /api/posts/<int:post_id>/likes — Unlike a post

- GET /api/posts/<int:post_id>/likes — Get like count and user IDs (optional)

 ## Friend Routes
- Send, accept, deny friend requests.

- GET /api/friends — Get current user’s friends

- POST /api/friends/request/<int:user_id> — Send a friend request

- PUT /api/friends/accept/<int:user_id> — Accept a friend request

- DELETE /api/friends/<int:user_id> — Remove friend or deny request

## Notification Routes
- Manage notifications for user actions (likes, comments, friend requests, etc).

- GET /api/notifications — Get all notifications for the current user
- POST /api/notifications — Create a new notification
- PUT /api/notifications/<int:notification_id> — Mark notification as read or update it
- DELETE /api/notifications/<int:notification_id> — Delete a notification

## Face Recognition Routes
- Handle face data and uploads.

- POST /api/faces/upload — Upload an image for face scan
