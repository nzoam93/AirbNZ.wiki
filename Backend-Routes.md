# Backend Routes
## HTML
+ `GET` / - `StaticPagesController#root`

## API Endpoints
### `users`
+ `GET /api/users/:id` - users show (see user's profile, listings, etc)
+ `POST /api/users` - create an account (sign up)

### `session`
+ `GET /api/session` - restore session
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `listings`
+ `GET /api/listings` - listings index (see all listings) 
+ `GET /api/listings/:id` - listings show (see specific listing)
+ `POST /api/listings` - listings create (create a listing)
+ `PATCH /api/listings/:id` - listings edit (edit a listing)
+ `DELETE /api/listings/:id` - listings delete (remove a listing)

### `reservations`
+ `GET /api/reservations` - reservations index (see all of a user's reservations) 
+ `GET /api/reservations/:id` - reservations show (see a specific reservation)
+ `POST /api/reservations` - reservations create (create a reservation)
+ `PATCH /api/reservations/:id` - reservations edit (edit a reservation)
+ `DELETE /api/reservations/:id` - reservations delete (remove a reservation)

### `reviews`
+ `GET /api/reviews` - reviews index (see all of a user's review) 
+ `GET /api/reviews/:id` - reviews show (see a specific review)
+ `POST /api/reviews` - reviews create (create a review)
+ `PATCH /api/reviews/:id` - reviews edit (edit a review)
+ `DELETE /api/reviews/:id` - reviews delete (remove a review)