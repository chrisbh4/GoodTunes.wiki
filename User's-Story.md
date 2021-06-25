# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the /signup page:
    * I would like to be able to enter my name, email, username, and preferred password on a 
    clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form and redirect to home page.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate 
    the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the /login page:
    * I would like to be able to enter my username and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form and redirect to home page.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user:
  * I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
    * When I'm on either the /signup or /login pages:
      * I can click on a Demo User (Take a tour) button to log me in and allow me access as a normal user.
        * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to home page displaying Most Liked Albums and Reviews.
      * So that I can easily log out to keep my information secure.
 
## REVIEWS

### Creating a review
* As a logged in user, I want to be able to:
  * When I'm on the '/albums/id page':
    * I can create a review for an album with form and create button.

### Viewing a review
* As a logged in or logged out user, I want to be able to view:
  * When I'm on the '/albums/id' page:
    * I can see all reviews for that album (by date created)
  * When I'm on the '/' page:
    * I can see the 5 most recent reviews by all users

### Editing a review
* As a logged in user, I want to be able to edit:
  * When I'm on the '/my-albums/reviews' page:
    * I can click 'Edit Button':
      * So that I can edit one of my reviews

### Deleting a review
* As a logged in user, I want to be able to delete:
  * When I'm on the '/my-albums/reviews' page:
    * After clicking the 'Edit Button':
      * 'Delete Button' appears:
        * So that I can delete my review

## ALBUM SHELF

### Creating a album to shelf
* As a logged in user, I want to be able to create an album shelf:
  * When I'm on the '/my-albums' page:
    * I can click 'Add shelf' and add a shelf 'name':
      * So that I can add a new shelf to 'My Albums' page

### Adding a album to shelf
* As a logged in user, I want to be able to add an album to shelf:
  * When I'm on the '/' page:
    * I can click '+ Button' to add album:
      * So that I can add an album to my shelf

### Viewing a album in shelf
* As a logged in user, I want to be able to view album in shelf:
  * When I'm on '/my-albums' page:
    * I can click album image and be redirected to '/albums/id' page:
      * So that I can view the selected album

### Deleting a album from shelf
* As a logged in user, I want to be able to delete an album from shelf:
  * When I'm on '/my-albums' page:
    * I can click 'Delete Button'
      * So that I can delete an album from my shelf

## ALBUM STATUS

### Updating a album to 'Listened to'
* As a logged in user, I want to be able to change 'Listened to' status of album:
  * When I'm on '/my-albums' page:
    * I can click 'Listened to Button':
      * So that I can change the status of an album in my shelf to 'Listened to'


 




