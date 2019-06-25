# Backend Routes

# HTML
* `GET StaticPagesController#root`

# API Endpoints (Backend)
## Users
* `POST /api/users`
    * User creation
* `GET /api/users/:id`
    * Return user information
* `DELETE /api/users/:id`
    * User deletion

## Session
* `POST /api/session`
    * User login
* `DELETE /api/session`
    * User logout

## WatchList
* `POST /api/users/:id/watch-list`
    * Adds video to `user`'s watchlist
* `GET /api/users/:id/watch-list`
    * Returns `user`'s watchlist
* `DELETE /api/users/:id/watch-list`
    * Removes video from `user`'s watchlist

## Genres
* `GET /api/genres`
    * Retrieves genres
* `GET /api/genres/:id`
    * Retrieves movies from specific genre

## Videos
* `GET /api/videos`
    * Video index
* `GET /api/video/:id`
    * Retrieves specific video given id provided