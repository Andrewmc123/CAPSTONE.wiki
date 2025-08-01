## Public Routes (No Auth Required)
- / - LandingPage – Landing page with login, signup, and demo user options

- /login - LoginForm – Login modal or full-page login

- /signup - SignupForm – Signup modal or full-page signup

## Routes (Login Required)

## Feedpage (home)
- /feed  – Home feed showing all photo posts

## CreatePostForm – Create new post with photo and optional face recognition
- /posts/new

## PostDetailPage – View a single post in detail, with likes and comments
- /posts/:postId

## EditPostForm – Edit an existing photo post
- /posts/:postId/edit



## User Profile Routes

## UserProfilePage – View another user's public profile
- /users/:userId

## MyProfilePage – View your own profile and your posts
- /profile

## EditProfileForm – Edit your user profile info
- /profile/edit

## Comments 


## CommentForm – Add, edit, or delete comments under posts
- Inside /posts/:postId

## Likes Inside post feed
- LikeButton Like or unlike a post

## Friends 

## FriendsPage – List of your current friends
- /friends

## FriendRequestsPage – View, accept, or deny incoming/outgoing friend requests
- /friend-requests

## Notifications

 - /notifications - NotificationsPage – View your recent notifications

## Face Recognition (BONUS)


## FaceUploadPage – Upload a photo to run face recognition
- /face/upload

## FaceMatchResults – Show friend matches from uploaded face
- /face/results


## Fallback *
- NotFoundPage – 404 - Page Not Found

