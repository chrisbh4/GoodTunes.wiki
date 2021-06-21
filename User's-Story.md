USERS
1. Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
When I'm on the /signup page:
> I would like to be able to enter my name, email, username, and preferred password on a clearly laid out form.
> I would like the website to log me in upon successful completion of the sign-up form and redirect to home page.
> So that I can seamlessly access the site's functionality
* When I enter invalid data on the sign-up form:
> I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
> So that I can try again without needing to refill forms I entered valid data into.

2. Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
> When I'm on the /login page:
>> I would like to be able to enter my username and password on a clearly laid out form.
>> I would like the website to log me in upon successful completion of the lob-up form and redirect to home page.
>> So that I can seamlessly access the site's functionality
* When I enter invalid data on the log-up form:
>> I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
>> So that I can try again without needing to refill forms I entered valid data into.

3. Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
> When I'm on either the /signup or /login pages:
>> I can click on a Demo User (Take a tour) button to log me in and allow me access as a normal user.
>> So that I can test the site's features and functionality without needing to stop and enter credentials.

4. Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
> While on any page of the site:
>> I can log out of my account and be redirected to home page displaying Most Liked Albums and Reviews.
>> So that I can easily log out to keep my information secure.
 
REVIEWS / LIKES 
* As a logged in user, I want to be able to:
> When I'm on the /albums/id page:
>> Create a review for an album.
>> Like/ Unlike an album.



1. Creating a review
* Logged in User 
> form that holds a textarea and post button ( option : include a star rating system 1-10 ) 
>> form is shown only to logged in Users that allows users to leave a review

2. Viewing a review
* All users on Home Page
>  number of reviews that appear on each album
* All Users on Album Page
> Show all reviews ( timestamp )
>> Logged in users will see a 'create a review' For

3. Editing / Deleting a review ( logged in only ) ( requires AJAX ) 
* shown on User's Home Page
* Shown on Album page 
* Edit / Delete Button
* Can only edit / delete user owned reviews 

5. Adding / Removing  a like ( logged in only ) ( requires AJAX )
* likes can be seen be everyone
* Can only like / remove likes that belong to that user  
* shows Total amount of likes ( number can go up / down )

7.ALBUM SHELF
* plus button that will add specified album into users album shelf
 2. Deleting a album
>> Delete button shown in the user's album shelf 
 3. Album status ( have listened , will listen )
* Icon (headphones , speaker , check-mark )  that shows if it has been listened too or not 
 




