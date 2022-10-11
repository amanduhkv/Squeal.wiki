# User Stories
## Users
### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the /signup page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.
### Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the /login page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
* When I enter invalid data on the log-up form:
  * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.
### Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the /signup or /login pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.
### Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the home page.
      * So that I can easily log out to keep my information secure.
 
## Reviews
### Create Review
* As a logged in user, I want to be able to create a new Review for a Business.
  * When I'm on the /new-review page:
    * I can write and submit a new Review.
      * So that I can share my opinions and experiences with others.
### Viewing Reviews
* As a logged in or logged out user, I want to be able to view a selection of the most recent Reviews for a given Business.
  * When I'm on the /businesses/<int:id> page:
    * I can view the ten most recently posted Reviews.
      * So that I can read the opinions and experiences of other business patrons.
* As a logged in or logged out user, I want to be able to view a specific Review and its associated Review Images.
  * When I'm on the /business/<int:id> page:
    * I can view the content of the Review, as well as the associated Review Images.
      * So that I can read the reviews and view the pictures that other people have from their experience with this business.
### Updating Reviews
* As a logged in user, I want to be able to edit my Review by clicking an Edit button associated with the Review anywhere that Review appears.
  * When I'm on the /businesses/<int:id> or /users/<int:id>/reviews pages:
    * I can click "Edit" to make permanent changes to the Reviews I have posted.
      * So that I can fix any errors I make in my Reviews.
### Deleting Reviews
* As a logged in user, I want to be able to delete my Review by clicking a Delete button associated with the Review anywhere that Review appears.
  * When I'm on the /businesses/<int:id>, or /users/<int:id>/review pages:
    * I can click "Delete" to permanently delete a Review I have posted.
      * So that when I realize I shouldn't have publicly said something, I can easily remove it.
## Businesses
### Create Business
* As a logged in user, I want to be able to create a new Business. 
  * When I'm on the /new-business page:
    * I can create a new business
      * So that I can showcase my business and place it on a platform where people can share their experiences with my business
### Viewing Businesses
* As a logged in or logged out user, I want to be able to view the various businesses around me
  * When I'm on the /home page:
    * I can view the first ten Businesses that are relevant to my interests.
      * So that I can see businesses around me that are relevant to my interests.
  * When I'm on the /businesses/<int:id> page:
    * I can view the details, including reviews and images, of a specific business
      * So that I can get more information on a specific business that is relevant to my interest
### Updating Businesses
* As a logged in user and business owner, I want to be able to edit my Businesses by going to a separate “my businesses” page.
  * If I’m a business owner and I'm on the /businesses/<int:id> page or /users/<int:id>/my-businesses page:
    * I can click "Edit" to make permanent changes to the Businesses I own.
      * So that I can fix any errors I make in my Review Images.
### Deleting Businesses
* As a logged in user and business owner, I want to be able to delete my businesses by clicking a Delete button anywhere that Review appears.
  * When I'm on the /businesses/<int:id>, or /users/<int:id>/my-businesses pages:
    * I can click "Delete" to permanently delete a Business I own.
      * So that if can remove my business from this platform
## Search/Filter
### Create Search
* As a logged in or logged out  user, I want to be able to create a new search for a Business.
  * When I'm on the /home page:
    * I can write and submit a new Search.
      * So that I can look for businesses that are relevant to my interests.
### Viewing Search/Filters
* As a logged in or logged out user, I want to be able to view a selection of the results for my searches for a given Business.
  * When I'm on the /businesses/ page:
    * I can view the ten most recently posted Businesses from the search/filter results.
      * So that I can see the businesses that are relevant to my interests
* As a logged in or logged out user, I want to be able to view the filters that an individual business falls under
  * When I'm on the /business/<int:id> page:
    * I can view the filters that are associated with an individual business next to their names
      * So that I can see the filters that are associated with an individual business.
## Images
### Create Image
* As a logged in user, I want to be able to create a new Image related to a Business. If I’m the owner of the Business, I want to be able to create a new Image related to the Business that is not associated with a Review.
  * When I'm on the /new-review or /users/<int:id>/my-businesses/<int:id> page:
    * I can submit a new Image.
      * So that I can share my experiences via photo with others.
### Viewing Images
* As a logged in or logged out user, I want to be able to view the images associated with a Business as well as the images for the Reviews for a given Business.
  * When I'm on the /businesses/<int:id> page:
    * I can view the first three images associated with the Business.
       * So that I can see the experiences of other business patrons.
  * When I'm on the /businesses/<int:id> page:
    * I can view the images associated with the ten most recently posted Reviews.
      * So that I can see the experiences of other business patrons.
* As a logged in or logged out user, I want to be able to view a specific Image.
  * When I'm on the /businesses/<int:id> page:
    * I can view the content of the Review, as well as the associated Review Images.
      * So that I can read the reviews and view the pictures that other people have from their experience with this business.
### Updating Images
* As a logged in user, I want to be able to edit my Image associated with the Review by clicking an Edit button associated with the Review anywhere that Review appears. As a business owner, I want to be able to edit my Image associated with my business on my business page.
  * When I'm on the /businesses/<int:id>, or /users/<int:id>/reviews pages:
    * I can click "Edit" to make permanent changes to the Review Images I have posted.
      * So that I can fix any errors I make in my Review Images.
  * If I’m a business owner and I’m on the /users/<int:id>/my-businesses/<int:id>/ page:
    * I can click “Edit” to change the pictures I posted
      * So that I can fix any errors I made uploading photos to my business
### Deleting Images
* As a logged in user, I want to be able to delete my Images associated with a Review by clicking a Delete button associated with the Review Image anywhere that Review appears. As a business owner, I want to be able to delete my Image associated with my business on my business page.
  * When I'm on the /businesses/<int:id>, or /users/<int:id>/reviews pages:
    * I can click "Delete" to permanently delete a Review Image I have posted.
      * So that if I’ve posted any photos I no longer wish to have online, I can remove it
  * If I’m a business owner and I’m on the /users/<int:id>/my-businesses/<int:id>/ page:
* I can click “Delete” to permanently delete a picture I posted
* So that if I’ve posted any photos I no longer wish to have online, I can remove it
Saved Businesses
Create Saved Business
As a logged in user, I want to be able to create a Saved Business list.
When I'm on the users/<int:id> page:
I can create a new Saved Business List.
So that I have convenient access to a business’ detail page.
As a logged in user, I want to be able to save a business to my Saved Business list.
When I’m on the businesses/<int:id> page:
I can save a new Saved Business.
So that I have convenient access to the details for my saved businesses.
Viewing Saved Businesses
As a logged in or logged out user, I want to be able to view the businesses I have saved
When I'm on the /users/<int:id>/saved-businesses page:
I can view the names of the businesses that I have saved
So that I can easily see details for businesses I have saved 
Deleting Saved Businesses
As a logged in user, I want to be able to delete a Saved Business from my Saved Business List.
When I'm on the /businesses/<int:id>, or /users/<int:id>/saved-businesses pages:
I can click "Delete" to permanently delete a Saved Business I have in my Saved Business List
So that if I’m no longer interested in a business, it no longer shows up in my Saved Business List


