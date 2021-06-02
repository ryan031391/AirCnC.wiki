``` javascript

{
  entities: {
    user: {
      1: {
        id: 1,
        username: brian,
        email: brian@gmail.com,
      },
      2: {
        id: 2,
        username: kevin,
        email: kevin@gmail.com,
      },
      3: {
        id: 3,
        username: steven,
        email: steven@gmail.com,
      }
    },
    houses: {
      1: {
        id: 1,
        location: '123 abc street, San Francisco, CA, 23456',  
        price: 250,
        rate: 4.3,
        owner_id: 1,
      },
      2: {
        id: 2,
        location: '456 def ave, Los Angeles, CA, 12345',  
        price: 180,
        rate: 4.6,
        owner_id: 3,
      }
    },
    rentalInfo: {
      1: {
        id: 1,
        house_id: 2,
        check_in: 'Mar 20th, 2021',
        check_out: 'Mar 21st, 2021',
        user_id: 2
      }
    },
    reviews: {
      1: {
        id:1
        house_id: 2,
        user_id: 2,
        score: 5,
        description: 'Perfect experience!',
      }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    checkInForm: ["Check out date cannot be blank"],
  },
  session: { currentUserId: 3 }
}
```