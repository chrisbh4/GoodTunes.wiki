# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Reviews

* A logged in user may delete one of their own Reviews, removing it from the list of visible Reviews without causing a refresh/redirect.

  * `DELETE /api/reviews/:id`

## Own

* A logged in user can own or un-own an Album with visible confirmation without causing a refresh/redirect.
  
  * `POST /api/shelf/album/:id/owns`
  * `DELETE /api/shelf/album/:id/owns`