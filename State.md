```js
{
 user: {
    id: 11,
    firstName: 'tyler',
    lastName: 'allen',
    email: 'tyler@email.com'
    },
 
 origin: { 
    lat: 38.123123, 
    lng: -122.12312, 
    streetAdress: '2713 Folsom St. SF CA' 
    },
 
 destination: { 
    lat: 38.453454, 
    lng: -122.45345, 
    streetAddress: '2268 Jackson St. SF CA' 
    },

 lyft: {
    },

 uber: {
     },

  ui: {
    loading: true/false
  },

  errors: {
    login: ["Incorrect username/password combination"],
    reviewForm: ["Review body cannot be blank"]
  },

  session: { currentUserId: 11 }
}
```