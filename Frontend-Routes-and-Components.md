# Frontend Routes and Components
## Component Structure
Component organization is structured as below:
* Root
    * App
        * NavBar
        * `<Component />`
        * Footer

## Front-end Routes
The following routes will render components from `<App />`:
* `/`
   * redirects to `/browse`
* `/browse`
    * HeroComponent
    * GenreComponent
* `/login`
    * SessionForm
* `/signup`
    * SessionForm
* `/watch/:videoId`
    * VideoShowComponent
* `/users/:userId`
    * UserComponent
    * WatchListComponent