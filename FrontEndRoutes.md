* `Root`
   * `App`
      * `NavBar`
       * (main component goes here)
       * `Footer`
The following routes, defined in App, will render components between NavBar and Footer.
* `/`
   * `Splash`
* `/login`
   * `SessionForm`
* `/signup`
   * `SessionForm`
* `/feed`
   * `TaskIndex`
      * `TaskIndexItem`
* `/taskers/:userId`
   * `ProfileComponent`

* `/tasks/new`
   * `TaskForm`
* `/tasks/:taskId`
   * `TaskShow`
* `/tasks/:taskId/edit`
   * `TaskForm`

