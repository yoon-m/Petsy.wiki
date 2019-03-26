# Sample State

```js
{
  entities: {
    products: {
      1: {
        id: 1,
        rating: 5,
        ownerId: 11,
        categoryIds: [11, 25],
        price: 4.99,
        description: 'dog sweater'
      },
      2: {
        id: 2,
        rating: 4,
        ownerId: 2,
        categoryIds: [1, 2],
        price: 14.99,
        description: 'horse bandana'
      },
      3: {
        id: 3,
        rating: 4.3,
        ownerId: 14,
        categoryIds: [4, 12],
        price: 8.99,
        description: 'snake gloves'
      }
    },
    users: {
      11: {
        id: 11,
        firstName: "Mike",
        email: 'example@gmail.com',
        profilePictureURL: 'example.com/1',
        gender: 'M',
        longitude: 40.714232,
        latitude: -73.9612889,
        birthday: '10/29/18',
        about: 'cool guy',
        fav_materials: 'pet stuff'
      },
      25: {
        id: 25,
        firstName: "Mike1",
        email: 'example1@gmail.com',
        profilePictureURL: 'example.com/2',
        gender: 'N/A',
        longitude: 4.7221312,
        latitude: -7.96134889,
        birthday: '03/02/99',
        about: 'also pretty cool',
        fav_materials: 'card games'
      }
    }
    shoppingCart: {
      1: {
        id: 1,
        user_id: 11,
        product_id: [2, 5, 12]
      },
      2: {
        id: 2,
        user_id: 25,
        product_id: [1, 3, 7]
      }
    }
  },
    reviews: {
      11: {
        id: 11,
        author_id: 5,
        rating: 3,
        product_id: 11,
        title: 'best horse bandana ever!',
        body: 'must have'
      },
      32: {
        id: 32,
        author_id: 1,
        rating: 5,
        product_id: 55,
        title: 'my snake hated these gloves',
        body: 'never buying these again.'
      }
    }
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    reviewForm: ["Review body cannot be blank"], ["Review must have a title"]
  },
  session: { currentUserId: 25 }
}
```