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
* index on `email, unique: true`
* index on `session_token, unique: true`

## videos
| Column Name  | Data Type | Details                       |
|--------------|-----------|-------------------------------|
| `id`         | integer   | not null, primary key         |
| `title`      | string    | not null, indexed             |
| `synopsis`   | string    | not null                      |
| `year`       | integer   | not null                      |
| `url`        | string    | not null, index, unique: true |
| `created_at` | datetime  | not null                      |
| `updated_at` | datetime  | not null                      |
* index on `title, unique: true`
* index on `url, unique: true`

## castings
| Column Name  | Data Type | Details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `video_id`   | integer   | not null, foreign key |
| `cast_id`    | integer   | not null, foreign key |
| `casting`    | string    | not null              |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |
* `video_id` references `videos`
* `cast_id` references `cast`

## cast
| Column Name  | Data Type | Details               |
|------------- |-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `name`       | string    | not null, indexed     |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |
* index on `name`

## genres
| Column Name  | Data Type | Details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `genre`      | string    | not null, indexed     |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |
* index on `genre`

## video_genres
| Column Name  | Data Type | Details               |
|------------- |-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `video_id`   | integer   | not null, foreign key |
| `genre_id`   | integer   | not null, foreign key |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |
* `video_id` references `videos`
* `genre_id` references `genres` 

## characters
| Column Name  | Data Type | Details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `character`  | string    | not null, indexed     |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |
* index on `character`

## video_characters
| Column Name      | Data Type | Details               |
|-------------     |-----------|-----------------------|
| `id`             | integer   | not null, primary key |
| `video_id`       | integer   | not null, foreign key |
| `character_id`   | integer   | not null, foreign key |
| `created_at`     | datetime  | not null              |
| `updated_at`     | datetime  | not null              |
* `video_id` references `videos`
* `character_id` references `characters` 

## lists
| Column Name  | Data Type | Details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `user_id`    | integer   | not null, indexed, foreign key |
| `video_id`   | integer   | not null, indexed, foreign key |
| `watched`    | boolean   | not null                       |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
* `user_id` references `users`
* `video_id` references `videos`