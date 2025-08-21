Backend API Routes
#  Authentication Routes
Handle user authentication and session management.

- POST /api/auth/login - Login user

- POST /api/auth/signup - Register new user

- GET /api/auth/logout - Logout user

- GET /api/auth/ - Check authentication status

- GET /api/auth/unauthorized - Unauthorized access response

# User Routes
Get or edit user data.

- GET /api/users/ - Get all users

- GET /api/users/<int:id> - Get one user

- GET /api/users/search?username=<username> - Search user by username

# Post Routes
Create, read, update, delete posts.

- GET /api/posts/ - Get all posts

- GET /api/posts/user/<int:user_id> - Get user's posts

- GET /api/posts/friends - Get friends' posts

- PUT /api/posts/<int:post_id> - Edit a post

- DELETE /api/posts/<int:post_id> - Delete a post

# Comment Routes
Manage comments on posts.

- GET /api/comments/ - Get all comments (optional feed)

- POST /api/comments/<int:post_id> - Add comment to post

- PUT /api/comments/<int:comment_id> - Edit a comment

- DELETE /api/comments/<int:comment_id> - Delete a comment

#  Like Routes
Handle likes on posts.

- POST /api/likes/<int:post_id> - Like a post

- DELETE /api/likes/<int:post_id> - Unlike a post

# Friend Routes
Send, accept, deny friend requests.

- GET /api/friends/ - Get current user's friends

- GET /api/friends/pending - Get pending friend requests

- POST /api/friends/add - Send a friend request

- POST /api/friends/accept/<int:friend_id> - Accept a friend request

- DELETE /api/friends/delete/<int:friend_id> - Remove friend

#  Notification Routes
Manage notifications for user actions (likes, comments, friend requests, etc).

- GET /api/notifications/ - Get all notifications for current user

- Camera & Face Recognition Routes
Handle face detection and recognition.

- POST /api/camera/detect - Detect faces in image

- POST /api/camera/recognize - Recognize face from encoding

- POST /api/camera/register - Register new face encoding

# Vault Routes
Manage secure content storage with face recognition.

- GET /api/vault/faces - Get user's face encodings

- DELETE /api/vault/faces/<int:face_id> - Delete face encoding

- GET /api/vault/content - Get vault content

- POST /api/vault/content - Add content to vault

