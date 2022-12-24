# Sample State
```{
  entities: {
    users: {
      5: {
        id: 5,
        username: "NZ",
        email: "nz@gmail.com"       
      },
      10: {
        id: 25,
        username: "CO",
        email: "co@gmail.com
      }
    },
    listings: {
        1: {
           id: 1, 
           ownerId: 5,
           title: "4 bedroom home",
           description: "With 4 beds, we can fit your family!",
           location: "Oakland, CA",
           price: $127,
           numBeds: 4,
           numBaths: 2
        },
        2: {
           id: 2, 
           ownerId: 10,
           title: "2-bedroom home",
           description: "Lovely one-of-a-kind home!",
           location: "Redwood City, CA",
           price: $94,
           numBeds: 2,
           numBaths: 1
        }
    },
    reservations: {
      1: {
        id: 1,
        reserverId: 10,
        listingId: 1,
        checkInDate: 12/24/22,
        checkOutDate: 12/27/22,
        numGuests: 4
      },
      2: {
        id: 2,
        reserverId: 5,
        listingId: 2,
        checkInDate: 12/24/22,
        checkOutDate: 12/27/22,
        numGuests: 2
      }
    },
    reviews: {
      1: {
        id: 1,
        reserverId: 10,
        listingId: 1,
        title: 'Great Place!",
        body: 'I loved my stay at this location!',
        numGuests: 4
      }
  }, 
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    listingForm: ["Listing form body cannot be blank"],
  },
  session: { currentUserId: 10 }
}