Database Schema
===============

`users`
-------------------------------------------------------------------

| column name | data type | details |
| :-- | :-: | :-- |
| `id` | integer | not null, primary key |
| `email` | string | not null, indexed, unique |
| `fname` | string | not null |
| `lname` | string | not null |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

-   index on `email, unique: true`
-   index on `session_token, unique: true`

`listings`
---------------------------------------------------------------------

`\
listings`
------------

| Column Name | Data type | Details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `name` | string | not null |
| `host_id` | string | not null, indexed |
| `description` | text | not null |
| `price` | integer | not null |
| `num_bedrooms` | integer | not null |
| `max_guests` | integer | not null |
| `num_beds` | integer | not null |
| `num_bathrooms` | float | not null |
| `kitchen` | boolean | not null, default: false |
| `heating` | boolean | not null, default: false |
| `wifi` | boolean | not null, default: false |
| `pets` | boolean | not null, default: false |
| `parking` | boolean | not null, default: false |
| `tv` | boolean | not null, default: false |
| `street_address` | string | not null |
| `city` | string | not null, indexed |
| `zip_code` | string | not null, indexed |
| `country` | string | not null, indexed |
| `lat` | decimal | not null |
| `lng` | decimal | not null |
| `created_at` | string | not null |
| `updated_at` | string | not null |

* * * * *

-   index on user_id, unique: true
-   index on city, zip_code, country
-   a listing belongs_to a host
-   a listing has many bookings
-   has unavailable_dates through bookings
-   has an average_rating through reviews

`reviews`
-------------------------------------------------------------------

| column name | data type | details |
| :-- | :-: | :-- |
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, indexed, foreign key |
| `chirp_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

-   `user_id` references `users`
-   `chirp_id` references `chirps`
-   index on `[:chirp_id, :user_id], unique: true`
-   index on `:user_id, unique: true`

// We don't need a separate index for `chirp_id` because the first index adds it for us.