## `/`

### User Landing page

This page shows sign-up and login possibilities. It also shows information about the application, reviews from our users, and will allow for a modal with a login and signup form form.

## `/user/:id`

### User profile page

This page will show a user profile page, where users will see their active groups and albums, with the option to create, update or delete their albums.

* `GET /albums/`
* `POST /albums`
* `PUT /albums/:id`
* `DELETE /albums/:id`
 
## `/albums/:id`

### Album page

This page will show an individual album page. Users will be able to see all items stored in the album, also they will be able to see who has access to this album, being able to change the authorization access, as well as add, delete items in the album.

* `GET /albums/:id/media`
* `POST /albums/:id/media`
* `DELETE /albums/:id`





