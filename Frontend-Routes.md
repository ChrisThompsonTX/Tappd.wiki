The components will be organized as follows:

* `Root`
   * `App`
      * `NavBar`
      * Main Component
      * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

* `/`
   * Splash
* `/login`
   * `SessionForm`
* `/signup`
   * `SessionForm`
* `/feed`
   * `CheckinIndex`
   * `CheckinIndexItem`
* `/users/:user_id`
   * `ProfileComponent`
   * `CheckinsIndex`
      * `CheckinsIndexItem`
* `/users/:user_id/checkin/:checkin_id`
   * `CheckinsShow`
* `/beverage/:beverageId`
   * `BeverageShow`
   * `CheckinIndex`
   * `CheckinForm`
   * `BeverageForm`
* `/brewery/:breweryId`
   * `BreweryShow`
   * `BreweryForm`
   * `CheckinsIndex`
   * `CheckinsIndexItem`