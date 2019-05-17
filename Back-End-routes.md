## HTML
- `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
- `POST /api/users` - sign up

### `session`
- `POST /api/session` - log in
- `DELETE /api/session` - log out

### `listings`
- `GET /api/listings` - receive all relevant listings
- `GET /api/listings/:id` - receive specified listing

### `bookings`
- `POST /api/listings/:listing_id/bookings` - book a listing
- `PATCH /api/bookings/:id` - edit a booking (bonus)
- `DELETE /api/bookings/:id` - cancel a booking (bonus)

### `reviews`
- `GET /api/listings/:listing_id/reviews` - receive all reviews for a listing
- `POST /api/listings/:listing_id/reviews` - create a review for a listing
- `PATCH /api/listings/:listing_id/reviews/:review_id` - edit a review (bonus)
- `DELETE /api/listings/:listing_id/reviews/:review_id` - delete a review (bonus)