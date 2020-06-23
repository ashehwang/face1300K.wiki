```
{
  entities: {
    users: {
      25: {
        id: 25,
        firstName: Ahri,
        lastName: Hwang,
        bio: "I am a lovely cat",
        homeTown: "Pleasanton",
        currentCity: "San Francisco",
      },
      144: {
        id: 144,
        firstName: Ashe,
        lastName: Hwang
      },
    },
    posts: {
      11: {
        id: 11,
        user_id: 1,
        body: "why is programming so hard",   
        photoUrl: "aa.io/photo.cat.jpg",
        reference_id: 1
      },
      25: {
        id: 25,
        user_id: 12,
        body: "why is state so hard",
        photoUrl: "aa.io/photo/1.jpg",     
        reference_id: 14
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
    modal
  },
  errors: {
    session: ["Incorrect username / password"],
    post: ["body cannot be blank!"],
    comment: ["cannot leave a blank comment."]
  },
  session: { id: 25 }
}
```