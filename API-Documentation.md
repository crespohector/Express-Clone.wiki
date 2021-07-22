# API-Routes

## Users
* Sign Up
  * `POST /signup`  
* Log In
  * `POST /login`

## Products
* Get all the products 
   * `GET /products`
* Get a specfic product
   * `GET /products/:id`

## Orders
* Get all orders from a user
   * `GET /user/:userId/orders`
* Get a specific order from a user
   * `GET /user/:userId/orders/:id`
* Create an order
   * `POST /orders`

## Reviews
* Get all reviews from a user
   * `GET /user/:userId/reviews`
* Get a specific review from a user
   * `GET /user/:userId/reviews/:id`
* Create a review
   * `POST /user/:userId/reviews`
* Edit a review
   * `PUT /user/:userId/reviews/:id`
* Delete a review
   * `DELETE /user/:userId/reviews/:id`