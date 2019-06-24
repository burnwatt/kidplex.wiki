# Sample State
```javascript
{
  entities: {
    videos: {
        4: {
        id: 4,
        title: "Toy Story",
        synopsis: "A cowboy doll is profoundly threatened and jealous when a new spaceman figure supplants him as 
                   top toy in a boy's room.",
        year: '1995',
        url: 'aws.videohosting.awesome/jkfhkjfh43809ujfsdkldsf',
      },
    },
    genres: {
      1: {
        id: 1,
        genre: "Pixar",
        video_ids: {[4, 13, 42, 2, 5]} 
      },
      2: {
        id: 2,
        genre: "Superheroes",
        video_ids: {[13, 23, 52, 7]} ,
      },
    users: {
      13: {
        id: 13,
        username: 'user13'
      },
    },
    list: {
      id: 13,
      video_ids: {[4]} 
      }
    }
  },
  ui: { },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { 
    id: 13 
  }
}