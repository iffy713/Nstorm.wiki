# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.



### Log in

* As a registered and unauthenticated user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.



### Demo User

* As an unregistered and unauthorized user, I would like an easy-to-find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log in and allow me access as a regular user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.



### Log Out

* As a logged-in user, I want to log out via an easy-to-find log-out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.

## Shopping Cart

### Add Products
* As a logged-in user, I want to add products into my shopping cart.
    * When I'm on the `/products/:productId` page:
        * I can click "Add to Cart" to add product into shopping cart.

### View Cart
* As a logged-in user, I want to view the products already in my shopping cart.
    * When I'm on the `/shopping-bag` page:
        * I can view all the products in my cart.

### Update Products
* As a logged-in user, I want to update the product quantity in the shopping cart.
    * When I'm on the `/shopping-bag` page:
        * I can increase or decrease the quantity of products in the cart.

### Remove Products
* As a logged-in user, I want to remove products from my shopping cart.
    * When I'm on the `/users/cart` page:
        * I can remove products in the cart.

## Order

### Create Orders
* As a logged-in user, I want to create order through checking out the shopping cart.
    * When I'm on the `/checkout` page:
        * I can click "Place Order" to create new order.

### View Order
* As a logged-in user, I want to view all the orders I have made.
    * When I'm on the `/my-account/my-orders` page:
        * I can view all the order in the past

### Update Order (Cancel Order)
* As a logged-in user, I want to cancel the order I have made.
    * When I'm on the `/my-account/my-orders` page:
        * I can click "cancel" to cancel my order.

### Delete Order
* As a logged-in user, I want to delete the order I have made.
    * When I'm on the `/my-account/my-orders` page:
        * I can click "Delete this order" to delete the record or this order.

## Address

### Create Address
* As a logged-in user, I want to create new shipping address.  
    * When I am on the `/my-account/address-book` page:
        * I can create new shipping address.


### View Address
* As a logged-in user , I want to view all address in my account.
    * When I'm on the `/my-account/address-book` page:
        * I can view all the shipping address I created.

### Update Address
* As a logged-in user, I want to update the information of my address.
    * When I'm on the `/my-account/address-book` page:
        * I can click "Update" to modify the address I posted.
            * I can update the street, city, state and zip code of address.

### Delete Address
* As a logged-in user, I want do delete the address I created.
    * When I'm on the `/my-account/address-book` page:
        * I can click "Delete" to delete the address I created.

## Review
### Create Review
* As a logged-in user, I want to create reviews to the products.
    * When I'm on the '/product/:productId' page:
        * I can click "Write a review" to create review to this product.

### View Reviews
* As a logged-in user, I want to view reviews of different products.
    * When I'm on the '/product/:productId' page:
        * I can view all the reviews to this product.
    * When I'm on the '/my-account/my-reviews' page:
        * I can view all the reviews I made.

### Update Review
* As a logged-in user, I want to update reviews I made.
    * When I'm on the '/my-account/my-reviews' page:
        * I can update reviews I have made.

### Delete Review
* As a logged-in user, I want to delete reviews I made.
    * When I'm on the '/my-account/my-reviews' page:
        * I can delete reviews I have made.

## Category
* As a logged-in user, I want to browser the products in each category.