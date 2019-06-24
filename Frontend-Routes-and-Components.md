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
   * redirects to /browse
* `/browse`
    * HeroComponent
    * GenreComponent
* `/login`
    * SessionForm
* `/signup`
    * SessionForm
* `/watch/:video_id`
    * VideoShowComponent
* `/users/:user_id`
    * UserComponent
    * ListComponent