```javascript
{
  session: {
    user: {
      id,
      username,
      email,
      profileImageUrl,
      bio
    }
  },

  posts: {
    [postId]: {
      id,
      userId,
      imageUrl,
      caption,
      createdAt,
      updatedAt,
      comments: [commentId],
      likes: [userId]
    }
  },

  comments: {
    [commentId]: {
      id,
      userId,
      postId,
      content,
      createdAt,
      updatedAt
    }
  },

  likes: {
    [postId]: {
      [userId]: true
    }
  },

  friends: {
    [userId]: {
      status: 'accepted' | 'pending' | 'requested'
    }
  },

  friendRequests: {
    incoming: [userId],
    outgoing: [userId]
  },

  faceRecognition: {
    upload: {
      file: null,
      status: 'idle' | 'uploading' | 'success' | 'error'
    },
    results: {
      matches: [
        {
          userId,
          confidenceScore,
          profileImageUrl,
          username
        }
      ]
    }
  },

  ui: {
    modals: {
      login: false,
      signup: false,
      commentForm: null,
      editProfile: false,
      postEditor: null
    },
    errors: {
      login: [],
      signup: [],
      post: [],
      comment: [],
      friend: [],
      faceRecognition: []
    }
  }
}
```