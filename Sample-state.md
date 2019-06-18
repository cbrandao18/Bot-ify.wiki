```javascript
{
  entities: {
    songs: {
      1: {
        id: 1,
        title: "Mob Ties",
        length: 180,
        album_id: 2,
        explicit: true
      },
      2: {
        id: 2,
        title: "Summer Games",
        length: 145,
        album_id: 5,
        explicit: true
      },
    },
    users: {
      11: {
        id: 11,
        username: "blue_toucan",
        email: blue_macaw@gmail.com,
        playlist_ids: [5, 13, 2],
        followed_playlist_ids: [1, 3]
      },
      12: {
        id: 12,
        username: "blue_macaw",
        email: blue_macaw@gmail.com,
      },
    },
    artists: {
      10: {
        id: 10,
        name: Drake,
      },
      11: {
        id: 11,
        name: Billie Eilish,
        album_ids: [5,7,8],
        popular_song_ids: [13,14,15,16,17]
      },
    }
    albums: {
      10: {
        id: 10,
        title: Scorpion,
        artist_id: 3,
        song_ids: [5,6,87,8,2],
      },
    }
    playlists: {
      17: {
        id: 10,
        title: My Fav Songs,
        owner_id: 3,
        description: "My fav songs of 2018",
      },
    }
  },
  ui: {},
  errors: {},
  session: {}
}