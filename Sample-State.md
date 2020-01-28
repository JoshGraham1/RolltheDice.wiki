```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "Frodo,
        email: "ilovetheshire@theshire.com"
        hosted_events: [2, 3]
        attending_events: [1, 5]
      },
      2: {
        id: 2,
        username: "Aragorn",
        email: "strider@ranger.com"
        hosted_events: [1, 5]
        attending_events: [2, 3, 7]
      },
      28: {
        id: 28,
        username: "Gimli",
        email: "betterthanlegolas@mbluemountains.com"
        hosted_events: [12, 34]
        attending_events: [1, 2, 5]
      }
    },
    events: {
      1: {
        id: 1,
        game: "DnD",
        description: "Bring a Character sheet and prepare for a short campaign through Mordor",
        location: 12
      },
      2: {
        id: 2,
        game: "Settlers of Catan",
        description: "I used to play this game with my uncle all the time, I need new settlers to play with",
        location: 11
      },
      12: {
        id: 12,
        game: "Splendor",
        description: "Come see if you can beat a dwarf at what he was born to do; hoarding gems",
        location: 10        
      }
    },
    locations: {
      10: {
        lat: -37.872272,
        long: 175.684326,
      },
      11: {
        lat: -39.283619,
        long: 175.561111,
      },
      12: {
        lat: -40.017651,
        long: 175.540237,
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    eventForm: ["Event game cannot be blank"],
  },
  session: { currentUserId: 28 }
}
```