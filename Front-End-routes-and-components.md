### Main Components/Hierarchy:
- `Root`
  - `App`
    - `NavBar`
    - `Root`
    - `Footer`

### Routes and Rendered Components:
- `/`
  - `Home`

- `/login`
  - `SessionForm`

- `/signup`
  - `CreateUserForm`

- `/listings`
  - `ListingsIndex`
    - `ListingsIndexItem`

- `/listings/:listingId`
  - `ListingShow`
    - `ListingShowDetail`
    - `CreateBookingForm`
    - `ListingReviewForm`
    - `Map`