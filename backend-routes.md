# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/user/:user_id` - returns individual user account information
+ `POST /api/users` - sign up
+ `PATCH /api/user/:user_id` - edit user's account information

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `products`
+ `GET /api/products` - return information about all products
+ `GET /api/products/:product_id` - returns information about a particular product

### `shopping cart`
+ `GET /api/user/:user_id/cart` - returns information about a particular user's cart
+ `PATCH /api/user/:user_id/cart` - edit a particular user's cart

### `reviews`
+ `GET /api/reviews` - returns all reviews on a particular product
+ `POST /api/reviews` - write a review
+ `DELETE /api/reviews` - remove a review