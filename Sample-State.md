```
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "coolguy123", 
        email: "coolguy123@gmail.com"
      },
      2: {
        id: 2,
        username: "demo",
        email: "demo@demosite.com"
      } 
    },
    songs: {
      1: {
        id: 1,
        songTitle: "Lovesick Girls",
        albumID: 1
      },
      2: {
        id: 2, 
        songTitle: "I Can't Stop Me",
        albumID: 2 
      },
    },
    albums: {
      1: {
        id: 1,
        albumTitle: "THE ALBUM",
        artistID: 1  
      },
      2: {
        id: 2,
        albumTitle: "Eyes Wide Open", 
        artistID: 2 
      }
    },
    artists: {
      1: {
        id: 1, 
        name: "BLACKPINK"
      },
      2: {
        id: 2,
        name: "TWICE"
      }
    },
    playlists: {
      1: {
        id: 1, 
        playlistName: "KPOP",
        userID: 1 
      }
    },
    ui: {
      loading: true/false, 
      modal: true/false
    },
    errors: {
      login: ["Incorrect Username/password combination"]
    },
    session: {
      currentUserID: 9001 
    }    
  }
}
```