## Auth
GET /api/auth

* This fetch is sent upon initial app load and on subsequent refreshes. It returns an object representing the current user if the user is logged in.

POST /api/auth/unauthorized

* This endpoint will be routed to the case that a protected route does not pass validations for the current user. It returns an object with an error property, which is an array with the value 'Unauthorized'.

POST /api/auth/signup

* This fetch sends the form data signup from data to the backend to process the creation of a new user. It returns an object representing the current user, after logging them in, if account creation succeeds.

POST /api/auth/login

* This fetch attempts to log in to a user with the provided credentials. It returns an object representing the current user if validation succeeds.

POST /api/auth/logout

* This fetch will log out the current user. It returns an object with the message 'User logged Out' if it succeeds.


## Users
GET /api/users/:userId
* This fetch will attempt to get the information of the user with a specific userId.
It returns an object with user information.

GET /api/users/:userId/orders/:orderId
* This fetch will attempt to get the information of the specific order for a specific user. If user and order exist, it returns an object with order details.

GET /api/users/:userId/orders
* This fetch will attempt to get the information of all orders for a specific user. If the user exists, it will return an array of order objects.

## Items
GET /api/items
* This fetch will attempt to get all the items listed on Scenthood. It returns an array of item objects

GET /api/items/:itemId
* This fetch will attempt to get the information for a specific item. If the item exists, it will return an object with item details.

POST /api/items
* This fetch will attempt to create a new item. If the request passes form validations, it will return an object with the new item details.

POST /api/items/:itemId
* This fetch will attempt to update the item. If the item exists and the request passes form validations, it will return an object with the new item details.

DELETE /api/items/:itemId
* This fetch will attempt to delete the item. If the item exists and belongs to the user, it will return the object {"status": "success"}.

POST /api/items/:itemId/favorite
* This fetch will attempt to add the item to the user's favorites. If the user is logged in and the item exists, it will return the 'favorite' object.

DELETE /api/favorites/:favId
* This fetch will attempt to unfavorite the item. If the user is logged in and the item is favorited by the user, it will then remove the favorite and return the object {"status": "success"}

## Orders
POST /api/orders
* This fetch will attempt to create an order for a logged-in user. If the user is logged in and the request passes form validations, it will create a new order and new Order Products for each item in the order and will return an object with order details.

POST /api/orders/:orderId/items/:itemId/reviews
* This fetch will attempt to create a review for a specific item in a specific order. If the request passes form validations, it will create a new review and return a review object.

## Reviews
POST /api/reviews/:reviewId
* This fetch will attempt to update an existing review. If the review belongs to a logged-in user, and the request passes form validations, it will update a review and return an object with review info.

DELETE /api/reviews/:reviewId
* This fetch will attempt to delete the review. If the review belongs to the user, it will delete the review and return an object {"status": "success"}.
