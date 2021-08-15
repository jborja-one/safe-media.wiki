# API-Routes

This app uses the following API routes to dynamically update our platform to create a modern feeling experience for our users.

## Group

* A logged-in user may Create, Update or Delete a Group, removing or updating it on/from their main group page without causing a refresh/redirect and upon confirmation.

  * `POST /api/groups`
  * `PUT /api/groups/:id`
  * `DELETE /api/groups/:id`

## Albums

* A logged-in user can Add, Update, or Delete an Album with visible confirmation without causing a refresh/redirect.
  
  * `POST /api/groups/:id/album`
  * `PUT /api/groups/:id/album/:id`
  * `DELETE /api/groups/:id/album/:id`

## Albums Comments

* A logged-in user can Add, Update, or Delete a Album Comment with visible confirmation without causing a refresh/redirect.
  
  * `POST /api/album/:id`
  * `PUT /api/album/:id`
  * `DELETE /api/album/:id`

