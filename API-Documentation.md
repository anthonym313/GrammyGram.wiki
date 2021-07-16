# API-Routes
This is a list of the API routes that serve the frontend with database information.

## Users
* A logged in user may delete one of their own images, removing it from the list of visible photos without causing a refresh.
  * `Delete /api/image/:id`
* A logged in user may add an image.
  * `POST /api/image/:id`
* A logged in user may update their avatar.
  * `PUT /api/user/:id`

## Sign-Up
* A new user may sign up to use the GrammyGram service.
  * `POST /api/user`



