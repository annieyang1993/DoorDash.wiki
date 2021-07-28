```
{

entities: {

    restaurants: {

      1: {
         id: 1,
         name: "Gongcha",
         email: "gongcha@hotmail.com",
         phone: 646-209-3360,
         location: "26-8 Marina Rd."
      },

      2: {
        id: 2,
        name: "Kongfu Tea",
        email: "kongfu@hotmail.com",
        phone: 646-210-3360,
        location: 26-10 Sunset Ave.
      }
    },

    items: {
      1: {
         id: 1,
         name: "taro slushie",
         quantity: 5,
         restaurant_id: 1,
         price: 5.99
      }
    },

    orders: {
      1: {
         id: 1,
         restaurant_id: 1,
         item_id: 1,
         quantity: 2,
         user_id: 11,
         checked_out?: false,
         filled?: false
      }
    },
    users: {
      11: {
        id: 11,
        username: "annieyang1993",
        email: "annieqiyang@gmail.com",
        location: "2203 mckay ave."
      },
      12: {
        id: 12,
        username: "blue_miracle",
        email: "susanqi@gmail.com",
        location: "28-40 Jackson Ave."
    },
  },

  ui: {
    loading: true/false,
    modal: true/false
  },

  errors: {
    login: ["Incorrect username/password combination"],
    restaurantForm: ["Restaurant location cannot be blank"],
  },

  session: { currentUserId: 25 }

}
```