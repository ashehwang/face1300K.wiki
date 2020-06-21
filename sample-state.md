```
{
  entities: {
    users: {
      25: {
        id: 25,
        username: "ahriteemo",
        authoredPostIds: [2,4,5, 12],
        authoredCommentIds: [2,4,5, 12],
        likedPostsIds: [5, 7, 129],
        friendsIds: [144, 256]
      },
      144: {
        id: 144,
        username: "yuroruby",
        authoredPostsIds: [1,3, 32],
        authoredCommentIds: [2,4,5, 12],
        likedPostsIds: [2, 5, 12]
        friendsIds: [25, 43]
      },
    },
    posts: {
      11: {
        id: 11,
        title: "why is programming so hard",
        body: "if it were easy people won't pay you as much",
        likedPeopleIds: [12, 15, 34, 124],
        commentsIds: [1,2,3]       
      },
      25: {
        id: 25,
        title: "why is state so hard",
        body: "you need more practice",
        likedPeopleIds: [1, 11, 74, 114],
        commentsIds: [1,2,3]        
      }
    },
   comments: {
      1: {
        id: 1,
        authorId: 12,
        content: "so sad"
       },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    session: ["Incorrect username / password"],
    post: ["body cannot be blank!"],
    comment: ["cannot leave a blank comment."]
  },
  session: { id: 25 }
}
```