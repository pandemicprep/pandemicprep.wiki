# Pandemic-prep

## User story
Entry page:
See: Welcome, header, featured products (couple), categories (bottom bar, very graphic).
Cart 
About,

If user: same + your name, orders (history), remember things in the cart across devices (cart db)
If admin: same + admin tab


## Click on category:
* Keep header, bottom bar, (search bar, cart, name if signed, orders, admin for admin user when signed in).
* List of cards with products (one column, or multi-column tbd)
* Sort by price up and down, reviews.
* Pagination: how many products per page?
* Stretch goal -> product of the day.
* Stretch goal -> Filter by price, by stars (reviews)

## Click on product:
* Expanded card (all page). Still keep header and footer(categories)
* Have all the info (name, price, photo, description, reviews, more products from the same category like related products), add to cart
* If you are logged in: add review
* Stretch goal: add shares to facebook, etc…

## Click on checkout:
* What’s in your cart. 
* Add quantity or delete. 
* Click on item and go back to its page.


Check out ->

## Check out:
* Three columns of sort, 
* 1. Sign it, 
* 2. Check out as guest, 
* 3. Summary of cart

### Username and password right there on the page -> 
* Back to cart, approve purchase (new purchase button) (or item bought instantly)
* Takes you to a form to get your information. 
* At the end of form it should offer to create account. 
* If you select create account two password fields will appear for you to enter your password (8+ characters, at least one number, one Uppercase) 
* Form has name, address, etc. (credit card hard coded and non editable) 
* Each email only once in db-> Back to cart, approve purchase (with new button) (or item bought instantly)
* Shows total, taxes, shipping, back to cart button ->  right there on the page

_After check out there should be a Thank you for your purchase, email sent (send real email-> stretch goal), continue shopping -> Home page_
_Order history: Show a list of previous orders, each order would take you to a page with the items ordered at that time. Show date, prices, etc._
_The list of all orders would show date and total price. _

##  Admin tab -> 
offer a couple of options: 1. See list of users in a user page, be able to delete users. From there click on a user and see purchase history.
2. See active orders and be able to change status (active, processing, shipped, cancelled)
3. Stretch goal -> create or edit products

_Stretch goal: user able to click on name and update user info (email, address, credit card, etc)_

When guest adds things to cart, that will be stored in the local storage, not our db. Only when they check out will the cart move to the db as well as their information into the user table


# Database: doomsday
## Table1: 
products (
id key, 
Title unique, 
description, 
imageId references images(id), 
Price integer
)
## Table2: 
categories (
id key, 
Name,
image
)
Table1 to Table2, many to many,
Table 6 
products_categories (
Id key,
productId references products(id),
categoryId references categories(id)
)
## Table3: 
reviews (
id key, 
creatorId references user(id)*, 
productId references products(id)*, 
score, 
Review text
)
Table1 to table3 -> one to many

## Table4: 
users (
id key, 
isAdmin boolean,
email unique, 
first name, 
last name, 
street,
City,
State,
Zipcode,
Country,
Phone unique,
credit card information unique, 
cartId references cart(id)
)
Table4 to table3 -> one to many 
## Table5: 
Cart ( 
id key,  
userId references users(id), 
quantity, 
status(active||processing||shipped||cancelled),
Date of update, 
total)
←----------------------------------------------->
## Table4 to table5 -> one to many
Here we need to decide if we’ll have one cart table with a status that changes and only one row can be active at a time, or if we’ll have 2 tables, one with an active cart, and one with historical data… Ask team and Natalie what they think.
One giant table
←------------------------------------------------>
## Table1 to table5 -> many to many
Table7
Products_carts (
Id key,
productId references products(id)
cartId references cart(id)
)

Table8
Images (
Id key,
productId references products(id),
Name,
Image bytea
)



_Stretch goal -> product of the day._
_Stretch goal -> Filter by price, by stars (reviews)_
_Stretch goal: add shares to facebook, etc…_
_send real email-> stretch goal_
_Stretch goal -> create or edit products_
_Stretch goal: user able to click on name and update user info (email, address, credit card, etc)_



# Nicolas’ proposed action plan:
* Build database and tables. Not the seed, or routes, just the tables.
* Build skeleton Front end. Every page, every section, but just with a word in each, little to no style.
* We divide the work into vertical slices where we connect the back to the front. I suggest we do one together first and then we each do a separate one.
* We leave the relational tables for last, which we may need to do together or at the very least with tons of communication


# Vertical slices:
* User creation (registration)
* User log in
* User retrieval (for admin)
* User deletion (for admin)
* User edit
* User authorization
* Product retrieval (get all)
* Product creation
* Categories retrieval (get all)
* Orders retrieval (get all - admin)
* Order retrieval (get active only - admin)
* Orders retrieval (get all for a user)
* Product categories (get products in category) ** relational
* Reviews retrieval (all for a product) ***
* Write review **
* Add to cart **
* Cart retrieval (get all for user)**
* Cart edit**



# Site map


* Main page
* Header
* Logo
* Search
* Search result products page (Main body)
* Name (if user) - drop down menu with:
* Order history
* Edit profile (Main body)
* Log out 
* Orders (if user)
* Orders page (Main body)
* Admin (if admin) - drop down menu with:
* List of users (main body)  Matthew
* Active orders    (main body)
* Sales report (stretch goal) (main body)
* Cart
* Cart page (main body)
* Checkout
* Confirm purchase (main body)
* Sign out as guest    (main body)
* Enter information and pay (main body)
* Register and pay (main body)
* Login and pay    (main body)
* Main body
* Some product cards
* Product page (with product details, reviews, other products in category)
* Main body bottom (Categories)
* Category icons
* Category page (main body)
* Product cards
* Product page (with product details, reviews, other products in category) (main body)


## Footer
## Trademark

# Main Body
* products
* Initial highlighted products - categories => Productslist
* Search result products - Categories => Productslist
* Product page - categories    => Product
* Category products page - categories => Productslist
* orders
* Cart page    => Cart
* Orders page    => Orders
* admin
* List of users (admin)    => Userlist
* Active orders (admin)    => Ordersactive   ??? Make the same as Orders????
* Sales report (admin)    => Sales
* user
* Confirm purchase options    => Checkout (ask for options guest, login…)
* As guest Enter information and pay => profile
* Register and pay => profile
* Login and pay    => Login
* Edit profile    => profile


**### Nico: Finish registration - login**
**### Falon: Product seeding (we don’t need a whole back to front)**
**###     Get products (back to front), by all, by category**
**### Matthew: users (get all) (back to front)**
**###     Search products (back to front) search directly in db**
**### Lou: Users (patch) (back to front) (checkbox to make admin or remove admin)**


Profile views
Registration - email - pass1 - pass2
Guest - all fields except for pass1 and pass2
User checkout - all fields except for email, pass1, pass2
Edit user - all fields with pass1, pass2 hidden, but able to reveal
login - email - pass1
