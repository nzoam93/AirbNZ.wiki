# Backend Routes
## HTML
+ `GET` / - `StaticPagesController#root`
## API Endpoints
### `users`
+ `GET /api/users` - returns the user information of displayed chirps and for the User Search feature
+ `POST /api/users` - sign up
### `session`
+ `GET /api/session` - restore session
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out
### `listings`
+ `GET /api/chirps` - returns relevant chirps (filtered by data/params)
+ `GET /api/chirps/:id` - returns chirp
+ `POST /api/chirps` - creates a chirp
+ `PATCH /api/chirps/:id` - edit a chirp
+ `DELETE /api/chirps/:id` - remove a chirp
### `reservations`
+ `POST /api/reservations` - make a reservation
+ `PUT /api/reservations/:id/edit` - edit a reservation
+ `DELETE /api/likes/:id` - delete a reservation