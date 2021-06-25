# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Reviews

* A logged-in user may view, add, delete or edit one of their own Reviews, removing it from the list of visible Reviews without causing a refresh/redirect.
  * `GET /api/reviews/:id`
  * `POST /api/reviews/:id`
  * `PUT /api/reviews/:id`
  * `DELETE /api/reviews/:id`

## Album Shelf - Creating a shelf
* A logged-in User can create , edit , delete an Album shelf with visible confirmation without causing a refresh/redirect
  * `GET  /api/shelves/new`
  * `POST /api/shelves/new`
  * `PUT /api/shelves/:name`
  * `DELETE /api/shelves/:name`

## Album Shelf - Owning an album

* A logged-in user can own or un-own an Album with visible confirmation without causing a refresh/redirect.
  * `POST /api/albums/:id/owns`
  * `DELETE /api/albums/:id/owns`

## Listened to

* A logged-in user can mark an album as listened to with visible confirmation without causing a refresh/redirect.

  * `PUT /api/albums/:id/`