## User Authentication

### User Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the home page:
    * I would like to be able to click "Sign Up" in the navbar to enter my first name, last name, email and preferred password on a clearly laid out form in a modal.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### User Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the home page:
    * I would like to be able to enter my email and password on a clearly laid out form in a modal
    * I would like the website to log me in upon successful completion of the login form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Log Out

* As a logged-in user, I want to log out via an easy-to-find logout button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the homepage.
      * So that I can easily log out to keep my information secure.

***

## Groups

### Viewing Groups

* As a logged-in user, I want to be able to view my active groups on my profile.
  * When I'm on the `/user/:id` page:
    * I can view my active groups.
      * So that I can manage and/or create new groups.

### Updating Groups

* As a logged-in user, I want to be able to edit my group's information.
  * When I'm on the `/user/:id/groups/:id` page:
    * I can click "Edit" to make permanent changes to my group's information.

### Deleting Groups

* As a logged-in business, I want to be able to delete a group.
  * When I'm on the `/user/:id/groups/:id` page:
    * I can click "Delete" to permanently delete a group upon confirmation.

***

## Albums

### Viewing Albums

* As a logged-in user, I want to be able to view my active albums on my group page.
  * When I'm on the `/user/groups/:id` page:
    * I can view my active albums.
      * So that I can add, delete or create new media items.

### Updating Album

* As a logged-in user, I want to be able to edit my group's information.
  * When I'm on the `/user/groups/:id/albums/:id` page:
    * I can click "Edit" to make permanent changes to my album's information.

### Deleting Album

* As a logged-in business, I want to be able to delete a album.
  * When I'm on the `/user/groups/:id/albums/:id` page:
    * I can click "Delete" to permanently delete an album upon confirmation.

***

## Comments

### Viewing Comments

* As a logged-in user, I want to be able to view all of the comments on an specific album that I have access to.
  * When I'm on the `/users/:id/albums/:id` page:
    * I can all of the comments on an album that I have access to, including my own.
      * So that I can delete or edit my comments.

### Create Comments

* As a logged-in user, I want to be able to create a comment for a specific album.
  * When I'm on the `/user/albums/:id/` page:
    * I can add a comment for an specific album.

### Updating Comments

* As a logged-in user, I want to be able to edit my comments to an specific album.
  * When I'm on the `/user/albums/:id/` page:
    * I can click "Edit" to make permanent changes to the comments I have created.


### Deleting Comments

* As a logged-in user, I want to be able to delete my comments.
  * When I'm on the `/user/albums/:id/` page:
    * I can click "Delete" to permanently delete the comments I have created.