# Database Schema
## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ has_many `playlists`
+ has_many `followed_playlists` through `playlist_follows`
+ has_many `played_songs` through `plays`

## `songs`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `title`           | string    | not null, indexed              |         
| `length`          | integer   | not null                       |
| `album_id`        | integer   | not null, indexed, foreign key |
| `explicit`        | boolean   | not null                       |
| `album_order`     | integer   | not null                       |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |
+ belongs_to `album`
+ has_one `artist` through `album`

## `artists`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `name`            | string    | not null, indexed         |
| `has_poster`      | boolean   | not null, default, false  |
| `created_at`      | atetime   | not null                  |
| `updated_at`      | datetime  | not null                  |
+ has_many `albums`
+ has_many `songs` through `album`

## `albums`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `title`           | string    | not null, indexed              |
| `artist_id`       | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |
+ belongs_to `artist`
+ has_many `songs`

## `playlists`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `title`           | string    | not null, indexed              |
| `owner_id`        | integer   | not null, indexed, foreign key |
| `description`     | text      | not null                       |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |
+ belongs_to `user` (owner_id)

## `playlist_song`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `playlist_id`     | integer   | not null, indexed, foreign key |
| `song_id`         | integer   | not null, indexed, foreign key |
| `order`           | integer   | not null                       |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |
+ joins table between playlist and songs to keep track of which songs are added to which playlists
+ belongs_to `playlist`
+ belongs_to `song`

## `playlist_follows`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `playlist_id`     | integer   | not null, indexed, foreign key |
| `follower_id`     | integer   | not null, indexed              |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |
+ joins table between playlist and users to keep track of which playlists users are following
+ belongs_to `playlist`
+ belongs_to `user` (follower_id)

## `plays`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `song_id`         | integer   | not null, indexed, foreign key |
| `user_id`         | integer   | not null, indexed              |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |
+ keeps track of which users played which songs
+ belongs_to `song`
+ belongs_to `user` who played the song