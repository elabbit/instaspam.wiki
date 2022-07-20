``` store = {
    session: {},
    post: {
        postId: {
          postdata,
          user: {userData of image}
            comment:{
                commentId: {
                        commentData,
                        user: {userData for who comments}
                    },
            },
          likes: {
                likeId: likeData,
            },
        },
    }
    userFollows: {normalizedUserData},
    followingUser: {normalizedUserData},
}
```