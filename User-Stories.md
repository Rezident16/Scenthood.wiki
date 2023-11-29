# User Stories

## Users

### Sign Up

- As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  - When I'm on the `/signup` page:
    - I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the sign-up form.
      - So that I can seamlessly access the site's functionality
  - When I enter invalid data on the sign-up form:
    - I would like the website to inform me of the validations I failed to pass and repopulate the form with my valid entries (except my password).
    - So that I can try again without needing to refill forms I entered valid data into.

### Log in

- As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  - When I'm on the `/login` page:
    - I would like to be able to enter my email and password on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the log-in form.
      - So that I can seamlessly access the site's functionality
  - When I enter invalid data on the log-in form:
    - I would like the website to inform me of the validations I failed to pass and repopulate the form with my valid entries (except my password).
      - So that I can try again without needing to refill forms I entered valid data into.

### Demo User

- As an unregistered and unauthorized user, I would like an easy-to-find and clear button on the `/login` page to allow me to visit the site as a guest without signing up or logging in.
  - When I'm on the `/login` page:
    - I can click on a Demo User button to log in and allows me access as a normal user.
      - So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

- As a logged-in user, I want to log out via an easy-to-find log-out button on the navigation bar.
  - While on any page of the site:
    - I can log out of my account and be redirected to the home page `/` displaying all the items I can buy.
      - So that I can easily log out to keep my information secure.

# Products
### Viewing all fragrances on site

- As a user, I want to be able to see a list of all products I can purchase.
  - From the page `/fragrances`:
    - I should see a list of fragrances available to order
    - I should be able to click on a fragrance to be navigated to that item’s page, `fragrances/:itemId`
    - On an item detail page I should be able to see the item’s image, description, order button, and adjust quantity (1-100).
    - Once added to the cart, the user should be redirected to the main page and also have a cart pop-up on the user’s screen

### Adding Items to the menu

- As a logged-in user, I want to be able to add new items.
- From the page `/users/:userId` or on the drop-down menu:
  The user should be able to see a button to add new products.
  - Upon clicking on a button, the user should see a pop-up modal with the form ‘Sell an item’
  - Form:
    - Name
    - Description
    - Price
    - Brand
    - Image
  - If there is any invalid data, the form should not be cleared and errors should clearly be displayed above the fields that have errors.
  - Upon a successful item creation, the modal should be closed and the user should be redirected to the new item: `/fragrances/:itemId`

### Deleting Items

- As an item owner I should be able to delete an item.
- From the page `/fragrances/:fragranceId` or `/users/:userId/`:
  - If a user owns the item, they should see the button ‘Delete Item’.
    - After clicking on a button, the pop-up should appear to confirm.
    - If the user deletes the item, the user should be redirected back to their profile page where they won’t be able to see the item

### Updating Items

- I want to be able to update items on the menu.
- From the page `/fragrances/:itemId` or the user details page `/user/:userId/`:
  - As an item owner, the user should see the button ‘Update Item’.
    - Upon clicking on a button, the user should see a pop-up modal with the form ‘Update Item’
    - Form:
      - Name
      - Description
      - Price
      - Brand
      - Image
    - If there is any invalid data, the form should not be cleared and errors should clearly be displayed above the fields that have errors.
    - Upon a successful item update, the modal should be closed, and/or the user should be redirected back to the item page

### Viewing Shopping Cart

- As a logged in or logged out user I want to be able to add items into my shopping cart. The shopping cart button should appear on any page
- When I click on the shopping cart icon:
  - A cart side bar modal should appear on the screen
  - If have have yet to add items into the shopping cart, I should see an empty shopping cart. There should be some text encouraging me to add items into my cart
- If I have added items into my cart, I would like to see the item, the price of the item, the quantity of the item and finally a button on the bottom of the pop-up window with the subtotal for my cart and text saying “Continue to Checkout”.

### Adding Items to Shopping Cart

- As a logged in or logged out user, I should be able add an item into my shopping cart by clicking on the item I would like and hitting a button labeled “Add to Cart”
- When an item is added, the pop-up window should automatically be opened. No longer showing an empty cart, but the item I have selected.
- By default the quantity should be set to 1.

### Updating Shopping Cart / Removing Items from Shopping Cart

- As a logged in or logged out user, I should be able to adjust the quantity of items in the Shopping Cart.
- I should have a quantity dropdown menu and a “Delete” button on each individual item. The quantity should be from 1-100 and instead of having a ‘0’ it should be replaced with the word “Remove”.
  - If the quantity is set to “Remove”, the item should be removed from the cart. The cart, and price (if applicable) should be updated.

### Confirming purchase

- As a logged out user with items in the cart, when clicking on the “Go to Checkout” Button, I should be redirected to the login page. The login page should also have a link to the sign-up page for users without an account.
- After successfully creating/logging in into an account, I should be redirected to `/checkout`. This page consists of my “Order Details”, the place I am ordering from, an image, the address and name, and the total, with taxes included. I should also be able to edit my shopping cart here. Finally, a button “Place my Order” that will “place” my order and be redirected to the `/users/:userId/orders` page. This page will contain similar details to the `/checkout` but without the “Place my Order” button and taking away the ability to edit the order.


## Reviews

### Create Reviews

- As a logged in user, I want to be able to post new reviews for a particular item after placing an order.
  - After the order:
    -On the order page '/user/:userId' I should be able to see all the items I ordered and leave a review on all of them 1 per item per order

### Viewing Reviews

- As a logged in _or_ logged out user, I want to be able to view reviews on any item.
  - The item's page `/fragrances/:itemId` will list the reviews for the item under the item's details.
  - If there are more than 20 reviews, the reviews section should be paginated (future implementation).
    - OPTIONAL Users should be able to see all of their reviews on their user page `/users/:userId/reviews`

### Updating Reviews

- As a logged in user, I want to be able to update a review I had previously written.
  - When I am on the `/items/:itemId` page or on `/users/:userId/reviews`:
    - I can click the "Edit" button to make permanent changes to a review I have posted.
      - Upon submission I will be redirected to `/fragrances/:itemId` page.

### Deleting Reviews

- As a logged in user, I want to be able to delete a review I had previously written.
  - When I am on the `/fragrances/:itemId` page:
    - I can click the "Delete" button to permanently delete the review.
      - Upon deletion, I will be redirected to the `/fragrances/:itemId` page.

# Favorites (Logged In)
### * Users should be able to view all of their favorite cars.
### * Users should be able to favorite cars.
### * Users should be able to delete products from their favorites.