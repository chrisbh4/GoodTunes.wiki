# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Album Shelf - Creating a shelf
* A logged-in User can create , edit , delete an Album shelf with visible confirmation without causing a refresh/redirect
  * `POST /api/shelves/new`
  * `PUT /api/shelves/:id`
  * `DELETE /api/shelves/:id`

## Album Shelf - Owning an album
* A logged-in user can own or un-own an Album (create a new entry in the albumList) with visible confirmation without causing a refresh/redirect.
  * `POST /api/shelves/:id/albums/:album-id/owns`
  * `DELETE /api/shelves/:id/albums/:album-id/owns`

## Listened to

* A logged-in user can mark an album as listened to with visible confirmation without causing a refresh/redirect.
 * `PUT /api/albumsList/:id/listenedTo`

//Bonus
* add API routes for reviews