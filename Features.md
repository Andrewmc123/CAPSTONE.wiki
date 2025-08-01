
Core Features
## 1.  User Authentication
Sign up, login, and logout functionality.

Session-based user tracking using Flask-Login.

Demo user access for quick app testing.

## 2. Posts
Users can create a post with a caption and optional image.

Each post is tied to its creator (user_id).

Displays post date and updated timestamp.

## 3. Comments
Users can comment on any post.

Each comment is linked to a user and a post.

CRUD functionality: Add, update, delete your own comments.

## 4. Likes
Users can like or unlike posts.

Like count updates dynamically per post.

Each like is linked to a user and a post.

## 5. Friends
Users can send, accept, or deny friend requests.

A friendship is mutual once accepted.

View your friends list from the profile or nav.

## 6. Notifications
Users receive real-time notifications for actions such as friend requests, post likes, and comments.
Each notification includes type (like, comment, friend), sender info, and timestamp.
Unread notifications are tracked and can be marked as read.
Notifications are displayed in the nav and profile.

## Bonus Features
## 7. Face Recognition
Real-time face recognition integrated using OpenCV and face_recognition.

Used for profile photo validation or identity tagging.

Enhances user trust and personalization.

## 8. Upload System
Upload profile image on signup or profile update.

Uploads stored securely and served via URL.

Preview functionality during upload.