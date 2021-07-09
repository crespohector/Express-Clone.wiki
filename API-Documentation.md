# API-Routes

## Users
* Sign Up
  * `POST /users/sign-up`  
* Log In
  * `POST /users/login`

## Cart
* Grab a user's cart
   * `GET /api/cart/:id`
* Edit a user's cart
   * `PUT/POST api/orders/:id`

## Order
* Grab orders
   * `GET /api/orders`
* Grab a specific order
   * `GET /api/orders/:id`
* Create an order
   * `POST /api/orders`
* Edit an order
   * `PUT/POST api/orders/:id`
* Delete a selected order
   * `DELETE /api/orders/:id`
 
## [Enter feature here]

  * `GET /questions`              - Gets all the questions
  * `GET /questions/:quesId`      - Gets a specific question
  * `POST /questions`             - Posts a new question
  * `PUT /questions/:quesId`      - Updates a specific question
  * `DELETE /questions/:quesId`   - Deletes a question

## [Enter feature here]

  * `GET /answers`              - Gets all answers
  * `GET /answers/:answerId`       - Gets a specific answer
  * `POST /answers`             - Posts a new answer
  * `PUT /answers/:answerId`      - Updates a specific answer
  * `DELETE /answers/:answerId`   - Deletes a answer