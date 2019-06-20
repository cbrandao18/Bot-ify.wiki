## HTML
`GET/ StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users` get users
* `GET /api/users/:id` info for one user
* `POST /api/users` sign up

### `session`
* `POST /api/session` log in
* `DELETE /api/session` log out

### `songs`
* `GET api/songs` returns songs based on `data/params` (ex: all liked songs, all songs in a certain playlist)
* `GET api/songs/:id` info for one song

### `artists`
* `GET api/artists` returns relevant artists
* `GET api/artists/:id` info for one artist

### `albums`
* `GET api/albums` returns relevant albums
* `GET api/albums/:id` info for one album

### `playlists`
* `GET api/playlists` returns relevant playlists
* `GET api/playlists/:id` info for one playlist
* `POST api/playlists` create playlist
* `PATCH api/playlists/:id` update playlist
* `DELETE api/playlists/:id` delete playlist

### `playlistSongs`
* `POST api/playlist_songs` add song to playlist
* `DELETE api/playlist_songs/:id` delete song from playlist

### `playlistFollows`
* `POST api/playlist_follows` follow a playlist
* `DELETE api/playlist_follows/:id` unfollow a playlist
