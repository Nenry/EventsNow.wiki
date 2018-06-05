```javascript
{

 entities: {
    events: {
      1: {
        id: 1,
        body: "description",
        host_id : 5,
        date: '5/1/2001',
        location: "123 sesame way..."
        city: "San Francisco"
      },
      2: {
        id: 2,
        body: "description2",
        host_id: 28,
        date: 10/2/3005,
        location: "543 open way..."
        city: "Oakland"
      }
    },
  tickets: {
      1 : {
        id: 1,
        event_id: 2,
        host_id: 5,
        order_id: 7
      }
    },
    users: {
      1: {
        id: 1,
        host_events_ids: [1, 5, 7],
        name: "Frodo Quagmire",
        attend_event_ids: [3, 8, 10],
        bookmark_ids: [7, 3, 1]
      }
    },
    category: {
      1: {
          id: 1,
          title: 'free'
      }
      2: {
         id: 2
         title: 'music'
      }
    }
  },
  session: {
    currentUserId: 25
  },
  ui: {
    loading: true/false
  }
  errors: {
    login: ["Credentials do not match"],
    eventForm: ["Title cannot be blank"]
  }
}
```