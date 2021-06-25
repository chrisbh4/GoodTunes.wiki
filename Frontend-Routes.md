# User-facing routes

## `/login`

### Log in page

This page displays a log in form

* `GET /login`
* `POST /login`



## `/signup`

This page displays a signup form.

### Sign up page

* `GET /signup`
* `POST /signup`



## `/`

This page displaces the ten most recent reviews, and ten randomly selected albums. This page also displays a navigation bar with login/signup or logout buttons. Each album also is linked to their album page. 

* `GET /`



## `/albums`

This page displays all albums. a logged in user can select each album and go to its page, as well as a navigation bar with login/signup or logout buttons.

* `GET /albums`



## `/albums/:id`

This page displays an individual Album with associated =reviews and saves, as well as a navigation bar with login/signup or logout buttons.  Logged in users can save the album and add it to their shelf.

* `GET /albums/:id`
* `POST /albums/:id/shelves/:name`
* `DELETE /albums/:id/shelves/:name`


## `/reviews/albums/:id`

This page displays the reviews for an individual Album. This will also display a navigation bar with login/signup or logout buttons, as well as a button to go back to the album page. Logged in uses can add reviews as well as update or delete their own reviews.

* `GET /reviews/albums/:id`
* `POST /reviews/albums/:id`
* `PUT /reviews/:id/albums/:id`
* `DELETE /reviews/:id/albums/:id`


## `/shelves`

this page displays all the shelves for a logged in user. As well as a navigation bar. The user can then click on the shelf to go to that shelves page.

* `GET /shelves`


## `/shelves/:name`

this page displays one shelf for a logged in user. A user can delete and add to their shelf here. As well as a navigation bar.

* `GET /shelves/:name`
* `POST /shelves/:name`
* `PUT /shelves/:name`
* `DELETE /shelves/:name`