``` {
  session: {
    user: {
      id: number,
      username: string,
      email: string,
      firstname: string,#
      lastname: string,
      profile_img: string,
      created_at: string,
      updated_at: string
    }
  },
  posts: {
    posts: {          // All posts
      [postId]: {
        id: number,
        user_id: number,
        body: string,
        image_url: string,
        created_at: string,
        updated_at: string,
        user: {
          id: number,
          username: string,
          profile_img: string
        },
        comments: array,    // Array of comment objects
        like_count: number,
        liked_by_user: boolean
      }
    },
    friendsPosts: {   // Friends' posts only
      [postId]: {
        // same structure as above
      }
    },
    userPosts: {      // Posts by specific users
      [userId]: {
        [postId]: {
          // same structure as above
        }
      }
    },
    loading: boolean,
    error: string | null
  },
  comments: {
    [postId]: {       // Comments organized by post
      [commentId]: {
        id: number,
        user_id: number,
        post_id: number,
        body: string,
        created_at: string,
        updated_at: string,
        user: {
          id: number,
          username: string,
          profile_img: string
        }
      }
    },
    loading: boolean,
    error: string | null
  },
  likes: {
    [postId]: {       // Likes organized by post
      [likeId]: {
        id: number,
        user_id: number,
        post_id: number,
        created_at: string
      }
    },
    loading: boolean,
    error: string | null
  },
  friends: {
    friends: {        // Accepted friends
      [userId]: {
        id: number,
        username: string,
        email: string,
        firstname: string,
        lastname: string,
        profile_img: string,
        created_at: string
      }
    },
    pending: {        // Pending friend requests (received)
      [userId]: {
        id: number,
        username: string,
        email: string,
        firstname: string,
        lastname: string,
        profile_img: string,
        created_at: string
      }
    },
    sent: {           // Sent friend requests
      [userId]: {
        id: number,
        username: string,
        email: string,
        firstname: string,
        lastname: string,
        profile_img: string,
        created_at: string
      }
    },
    loading: boolean,
    error: string | null
  },
  notifications: {
    notifications: {  // All notifications
      [notificationId]: {
        id: number,
        sender_id: number,
        recipient_id: number,
        notification_type: string,  // 'friend_request', 'post_like', 'post_comment'
        post_id: number | null,
        comment_id: number | null,
        is_read: boolean,
        created_at: string,
        sender: {                  // Populated sender info
          id: number,
          username: string,
          profile_img: string
        }
      }
    },
    unread_count: number,
    loading: boolean,
    error: string | null
  },
  users: {
    [userId]: {       // Other users' data
      id: number,
      username: string,
      email: string,
      firstname: string,
      lastname: string,
      profile_img: string,
      created_at: string,
      updated_at: string
    },
    loading: boolean,
    error: string | null
  },
  // Optional: Face recognition and vault state
  faceRecognition: {
    faces: {
      [faceId]: {
        id: number,
        user_id: number,
        encoding: array,    // Face encoding data
        sample_image: string,
        created_at: string
      }
    },
    loading: boolean,
    error: string | null
  },
  vault: {
    content: {
      [contentId]: {
        id: number,
        owner_id: number,
        face_id: number | null,
        content_type: string,  // 'image', 'video', 'text'
        file_path: string | null,
        text_content: string | null,
        created_at: string
      }
    },
    loading: boolean,
    error: string | null
  }
} ```