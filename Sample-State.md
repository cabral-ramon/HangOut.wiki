Sample State

```
{
  entities: {
    groups: {
      1: {
        id: 1,
        name: "bird watchers",
        member_ids: [11, 23, 25],
        event_ids: [2, 25],
      },
      2: {
        id: 2,
        name: "Hiking club",
        member_ids: [13, 2, 25],
        event_ids: [11, 6],
      },
      3: {
        id: 3,
        name: "Learn Spanish",
        member_ids: [11, 2, 25, 13, 23],
        event_ids: [3, 4],
      }
    },
    users: {
      11: {
        id: 11,
        username: "blue_macaw",
        
      }
      23: {
        id: 23,
        username: "blue_parakeet",
      },
      25: {
        id: 25,
        username: "blue_toucan",
      }
    }
    events: {
      11: {
        id: 11,
        group_id: 2,
        rsvp_ids: [11, 23, 25],
      }
      23: {
        id: 23,
        group_id: 2,
        rsvp_ids: [11, 23, 25],
      },
      25: {
        id: 25,
        group_id: 1,
        rsvp_ids: [11, 23, 25],
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: {
    id: 57,
    username: "blue_hawk",
    img_url: "https://cdn.pixabay.com/photo/2013/12/29/03/47/hawk-234999_960_720.jpg"
  }
}
```