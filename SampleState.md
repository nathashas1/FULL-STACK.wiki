```javascript
{
  entities: {

    tasks: {
      1: {
        id: 1,
        body: "task",
        authorId: 11,
      },
      2: {
        id: 2,
        body: "task",
        authorId: 25,
      },
    },
    users: {
      11: {
        id: 11,
        username: "blue_macaw",
        createdtasks: [1, 3],
        imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"  
      },
      25: {
        id: 25,
        username: "blue_toucan",
        createdtasks: [2, 5],
        imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      }
    }
  },

  ui: {
    loading: true/false
  },

  errors: {
    login: ["Incorrect username/password combination"],
    taskForm: ["task body cannot be blank"],
  },

  session: { currentUserId: 25 }
}
```