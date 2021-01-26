Components are organized as follow:

* `Root`
  * `App`
    * `NavBar` component
    * `LeftSideBar` component
       * `Trending` Component - Videos uploaded 1 day ago with most views
       * `History` Component
       * `Playlist` Component
    * `TopTagBar` component - filters the videos displayed by selected tag

The following routes, defined in App, will render components below `navBar` component:

* `/`
  * `Splash`
* `/watch?video_id`
  * `WatchComponent`
     * `CommentComponent`
     * `AutoPlayComponent`
