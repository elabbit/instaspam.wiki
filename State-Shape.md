``` store = {
    session: {},
    post: {
        postId: {
          postdata,
          userId,
          likes: {
                likeId: likeData,
            },
        },
    }
    comment:{
                commentId: {
                        commentData,
                        userId
                    },
            },
    user:{
          userFollows: {normalizedUserData},
          followingUser: {normalizedUserData},
          }
}
```