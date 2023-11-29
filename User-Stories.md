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

# Reviews
### * Users should be able to view all reviews on a Product.
### * Logged-In Users who purchased a product should be able to create a review for a Product.
### * Users should be able to update their reviews for a Product.
### * Users should be able to delete their reviews from a Product.
# Shopping Cart
### * Users should be able to view all cars added to their cart.
### * Users should be able to add cars to their shopping cart.
### * Users should be able to remove cars from their shopping carts.
### * Users should be able to perform a "transaction" to complete their purchase.
# Favorites (Logged In)
### * Users should be able to view all of their favorite cars.
### * Users should be able to favorite cars.
### * Users should be able to delete products from their favorites.