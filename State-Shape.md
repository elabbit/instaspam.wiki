``` store = {
    session: {},
    image: {
        imageId: {
          imagedata,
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