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

## Genres
* `GET /api/genres`
    * Retrieves genres
* `GET /api/genres/:id`
    * Retrieves movies from specific genre

## Videos
* `GET /api/browse`
    * Videos index/homepage
* `GET /api/browse/:id`
    * Retrieves video (Video SHOW page)