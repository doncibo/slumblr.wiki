```javascript...
{
 entities: {
  users: {
   1: {
     id: 1,
     username: "demo",
     email: "user@demo.com",
   },
   2: {
     id: 2,
     username: "yusuke",
     email: "yusuke@demo.com",
   },
   2: {
     id: 3,
     username: "doncibo",
     email: "doncibo@demo.com",
   }
  },
  people: {
    1: {
     id: 1,
     follower_id: {2, 3},
     post_id: {1, 2, 3},
    },
    2: {
     id: 2,
     follower_id: {3},
     post_id: {1, 2, 3, 4},
    },
    3: {
     id: 3,
     follower_id: {2},
     post_id: {1, 2, 3, 4},
    }
  },
  comments: {
    1: {
     id: 1,
     comment: "comment text",
     like_id: {5},
     created_at: date
    },
    2: {
     id: 1,
     comment: "so cool",
     like_id: {6},
     created_at: date
    },
  },
  likes: {
    1: {
     id: 1,
     user_id: 1
    },
    2: {
     id: 2,
     user_id: 1
    },
    3: {
     id: 3,
     user_id: 2
    },
    4: {
     id: 4,
     user_id: 1
    },
    5: {
     id: 5,
     user_id: 2
    },
    6: {
     id: 6,
     user_id: 3
    },
  },
  posts: {
    1: {
     id: 1,
     title: "first post"
     comments: {1, 2},
     like_id: {1, 3},
     description: "look at this dog",
     created_at: date
    },
    2: {
     id: 2,
     title: "second post"
     comments: {},
     like_id: {},
     description: "look at this penguin",
     created_at: date
    },
    3: {
     id: 3,
     title: "vid of somethin"
     comments: {},
     like_id: {4},
     description: "look at this piglet",
     created_at: date
    },
    4: {
     id: 4,
     title: "what up mane"
     comments: {},
     like_id: {2},
     description: "hello",
     created_at: date
    },
  },
  followers: {
    1: {
     follower_id: 1
    },
    2: {
     follower_id: 2
    },
    3: {
     follower_id: 3
    },
  },
 }
 session: {
   id: 1
 },
 errors: {
   session: []
 }
}
```
