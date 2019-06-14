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

## `songs`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `title`           | string    | not null, indexed         |         
| `length`          | integer   | not null                  |
| `album_id`        | integer   | not null, indexed         |
| `explicit`        | boolean   | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
+ belongs_to `album`
+ `album_id` foreign key to `albums` table
+ has_one `artist` through `album`

## `artists`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `name`            | string    | not null, indexed         |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
+ has_many `albums`
+ has_many `songs` through `album`

## `albums`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `title`           | string    | not null, indexed         |
| `artist_id`       | integer   | not null, indexed         |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
+ belongs_to `artist`
+ has_many `songs`