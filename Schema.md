# Database Schema
## users
| Column Name       | Data Type | Details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `username, unique: true`

## videos
| Column Name  | Data Type | Details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `title`      | string    | not null, indexed     |
| `synopsis`   | string    | not null              |
| `year`       | integer   | not null              |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |
## castings
## actors
## genres
## video_genres
## characters
## video_characters
## lists