### Main Components/Hierarchy:
- `Root`
  - `App`
    - `NavBar`
    - `Root`
    - `Footer`

### Routes and Rendered Components:
- `/`
  - `Home`
  - `SessionForm`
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