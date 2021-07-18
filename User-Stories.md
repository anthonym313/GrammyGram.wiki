# User Stories

## Users

### Signup
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the /signup page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass
        * and repopulate the form with my valid entries (except my password).
        * and prompt me on which required fields I need to fill out.
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User
* As an unregistered and unauthorized user, I would like an easy-to-find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the home page.
      * So that I can easily log out to keep my information secure.

### Profile
* As a logged in user, I want to go to a page that shows all of my images.
  * While on the profile page:
    * I can see all the photos that I have uploaded.
    * I can delete one of my photos
    * I can update my avatar

### Images
* As a user, I would like to upload an image and delete an image to share my photo with other users.
  * While on the feed:
    * I can see photos of my followings
  * While on my photo:
    * I can edit the photo caption
    * I can delete the photo or caption

### Likes
* As a user, I want to be able to like or dislike a photo to give my very famous opinion to the world!
  * While on a photo or feed:
    * I can like or dislike a photo
    * I can return the like or dislike status to the default neutral state

### Commenting
* As a user, I want to be able to comment on a photo to share my thoughts about another users Grammy.
  * While on a photo:
    * I can post a comment
    * I can edit a comment
    * I can delete a comment

### Feed
* As a user, I want to be able to view the posts of my followings photos
  * While on the feed page
    * I can click on a username to go to that user's profile page
    * I can award a instagrammy or dislike a photo.


### Errors
* As a user, when there is an error, I want to be taken to a error page
  * While on the error page:
    * I can click on a button that takes me back to the feed

### Followers(Bonus)
* As a user, I want to be able to add or delete a user from my following list.
  * While on a user's profile page:
    * I can click a button to follow or unfollow a user
  * While viewing the feed:
    * Unfollowed user's posts do not show in my feed

