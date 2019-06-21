## Organization:
* `Root`
  * `App`
    * `NavBar`
    * (main component)
    * `Footer`

## Routes
* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/browse/featured` (Navigated from Home button from NavBar)
  * `NotFollowedArtistsComponent`
* `/account`
  * `ProfileComponent`
* `/search`
  * `SearchComponent`
* `/library`
  * `LibraryComponent`
    * `PlaylistsIndex`
      * `PlaylistIndexItem`
  * `LibraryNavBar`
* `/library/songs`
  * `SongsIndex`
    * `SongsIndexItem`
* `/playlist/:id/edit`
  * `PlaylistForm`
* `/playlist/create`
  * `PlaylistForm`
* `/playlist/:id`
  * `PlaylistShow`