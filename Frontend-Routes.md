## Auth Routes (No Auth Required)
Path	Component	Description
/	LandingPage	Welcome screen with login/signup/demo
/login	LoginForm	Login form modal or standalone page
/signup	SignupForm	Signup form modal or standalone page
 ## Protected Routes (Login Required)
Path	Component	Description
/home	FeedPage	Main feed showing all posts
/posts/new	CreatePostForm	Create a new post with caption + photo
/posts/:postId	PostDetailPage	View single post w/ likes and comments
/posts/:postId/edit	EditPostForm	Edit your post

## User Profile Routes
Path	Component	Description
/users/:userId	UserProfilePage	View someone else's public profile
/profile	MyProfilePage	View your own profile and posts
/profile/edit	EditProfileForm	Edit your profile info

## Comment Routes (Inline or Modal)
Context	Component	Description
Inside /posts/:id	CommentForm	Add, edit, or delete comments
 Likes (Inline)
Context	Component	Description
Inside post tiles	LikeButton	Like or unlike a post

## Friends System
Path	Component	Description
/friends	FriendsPage	List of all current friends
/friends/requests	FriendRequestsPage	Handle friend requests (accept/deny)

## Face Recognition
Path	Component	Description
/faces/upload	FaceUploadPage	Upload a photo for face recognition
/faces/match	FaceMatchResults	Show face match results from your friends