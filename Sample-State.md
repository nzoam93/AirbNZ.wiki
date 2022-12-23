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
           owner_id: 5,
           title: "4 bedroom home",
           description: "With 4 beds, we can fit your family!",
           location: "Oakland, CA",
           price: $127,
           num_beds: 4,
           num_baths: 2
        },
        2: {
           id: 2, 
           owner_id: 10,
           title: "2-bedroom home",
           description: "Lovely one-of-a-kind home!",
           location: "Redwood City, CA",
           price: $94,
           num_beds: 2,
           num_baths: 1
        }
    },
    reservations: {
      1: {
        id: 1,
        reserver_id: 10,
        listing_id: 1,
        check_in_date: 12/24/22,
        check_out_date: 12/27/22,
        num_guests: 4
      },
      2: {
        id: 2,
        reserver_id: 5,
        listing_id: 2,
        check_in_date: 12/24/22,
        check_out_date: 12/27/22,
        num_guests: 2
      }
    }
  }, 
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    HouseForm: ["House form body cannot be blank"],
  },
  session: { currentUserId: 10 }
}