```js
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "beyonce@beyonce.com",
        firstName: "Beyonce",
        lastName: "Isawesome", 
        listingsIds: [1], 
        bookingsIds: [1]
      }
    },
    listings: {
      1: {
        id: 1,
        userId: 1,
        name: "Breezy treetop perch",
        description: "Hilltop treehouse with gorgeous views in Marina district.",
        price: 93,
        numBedrooms: 3,
        maxGuests: 5,
        numBeds: 3,
        numBathrooms: 2,
        kitchen: true,
        heating: true,
        wifi: true,
        pets: true,
        parking: false,
        tv: true,
        streetAddress: "4385 Lombard Street",
        city: "San Francisco",
        zipCode: "90041",
        lat: 37.775325,
        lng: -122.459472
      }
    },
    reviews: {
      1: {
        id: 1,
        authorId: 1,
        bookingId: 1,
        body: "Super high up in the sky!",
        rating: 5,
        createdAt: "2019-03-08"
      }
    },
    bookings: {
      1: {
        id: 1,
        guestId: 1,
        listingId: 1,
        checkInDate: 2019-03-02,
        checkOutDate: 2019-03-06,
        numGuests: 2
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    bookingsFormStart: ["Start date is required"]
    bookingsFormEnd: ["End date is required"]
  },
  session: { currentUserId: 1 }
}
```