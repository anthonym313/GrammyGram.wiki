# Frontend Routes

## `/` page

## LANDING PAGE
If user logged in then `/` shows a feed else it shows the log in page.
## `/`
### Log in
Displays a log in form
* `GET /users/login`
* `POST /users/login`

## `/signup`
### Sign up page
Displays a sign up form
* `GET /users/signup`
* `POST /users/signup`

### Feed
This page displays a 
* `GET /`
* `GET /feed`
* `GET /image/:id`
* `GET /user/:id`

## `/user/username` page
### User Profile page
This page displays the users profile
* `GET /user/:id`
* `PUT /user/:id`
* `DELETE /user/:id`

## Upload User page
* `GET /user/upload`
* `POST /user/upload/:id`

### Explore page
This page displays all the users that are using the app.
`/explore`
* `GET /user/:id`

## Page Not Found
### `/not-found`








