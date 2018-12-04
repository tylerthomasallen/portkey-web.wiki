# Backend Routes

## HTML
  * `GET / StacticPagesController#root`

## API Endpoints

### `users`
  * `POST /api/users` - sign up
  * `GET /api/users` - returns the user information for profile page
### `session`
  * `POST /api/session` - login
  * `DELETE /api/session` - logout
### `search`
  * `GET /api/search/:info` - returns address information for origin or destination
### `lyft`
### `uber`