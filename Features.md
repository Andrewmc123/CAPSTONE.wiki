
Core Features
## 1.  User Authentication
Sign up, login, and logout functionality.

Session-based user tracking using Flask-Login.

Demo user access for quick app testing.

2. ## Posts
Users can create a post with a caption and optional image.

Each post is tied to its creator (user_id).

Displays post date and updated timestamp.

3. ## Comments
Users can comment on any post.

Each comment is linked to a user and a post.

CRUD functionality: Add, update, delete your own comments.

4. ## Likes
Users can like or unlike posts.

Like count updates dynamically per post.

Each like is linked to a user and a post.

5. ## Friends
Users can send, accept, or deny friend requests.

A friendship is mutual once accepted.

View your friends list from the profile or nav.

 Bonus Features
6. ## Face Recognition
Real-time face recognition integrated using OpenCV and face_recognition.

Used for profile photo validation or identity tagging.

Enhances user trust and personalization.

7. ## Upload System
Upload profile image on signup or profile update.

Uploads stored securely and served via URL.

Preview functionality during upload.