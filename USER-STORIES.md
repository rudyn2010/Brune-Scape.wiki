## Users 

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I am on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form. 
    * I would like the website to log me in upon successful completion of the sign-up form. 
      * So that I can seamlessly access the site's functionality 
    * When I enter invalid data on the sign-up form:
      * I would like the website to inform me of the validations I failed to pass.
        * So that I can try again this time entering valid information to the form.

### Log In 

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form. 
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form. 
    * I would like the website to log me in upon successful completion of the log-in form.
      * So that I can seamless access the site's functionality
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password). 
      * So that I can try again without needing to refill forms I entered valid data into. 

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to top and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the main splash page. 
      * So that I can easily log out to keep my information secure.

## Decks 

### Create Decks 

* As a logged in user, I want to be able to create new decks that will be groups of cards for a single topic. 
  * When I'm on the `/decks` page:
    * I will be able to create a new deck.
      * The deck will be used as the organizational way of grouping cards by a similar topic for studying later.

### Viewing Decks

* As a logged in user, I want to be able to view the collection of all the decks that I have created.
  * When I'm on the `/decks` page:
    * I can view the decks that I have created in the past.
      * So that I can read and interact with them and study the material that the decks were created for. 

### Updating Decks

* As a logged in user, I want to be able to edit my Decks by clicking an Edit button associated with the Deck from the dashboard. 
  * When I'm on the `/decks` page:
    * I can click "Edit" or the 3 dot icon to make permanent changes to the deck that I have already created. 
      * So I can add and remove cards when new study material is needed or when cards become outdated.

### Deleting Decks

* As a logged in user, I want to be able to delete my Decks by clicking a Delete button associated with the Deck anywhere the Deck appears.
  * When I'm on the `/decks` page:
    * I can click "Delete" or into a drop down menu with Delete or Remove to permanently remove a deck that I have created. 
      * So that when I am studying, I can easily remove it and declutter my dashboard of decks. 

## Cards

### Create Cards

* As a logged in user, I want to be able to create new Cards that will be associated with pre-existing Deck.
  * When I'm on the `/decks/<int:deckId>/cards` page:
    * I can create and write a new card that will be associated with a Deck.
      * So that I can revisit them and study them in the future.

### Viewing Cards

* As a logged in user, I want to be able to view the collection of cards within a Deck.
  * When I'm on the `/decks/<int:deckId>/cards` page:
    * I can view all the cards that I have created for an existing Deck.
      * So that I can interact with them and use them for their study purposes. 

### Updating Cards

* As a logged in user, I want to be able to edit the cards that I have made by click an Edit button associated with the card anywhere the card appears.
  * When I am on the `/decks/<int:deckId>/cards` page:
    * I can click "Edit" to make permanent changes to the cards that I have created.
      * So that I can fix any errors or update any information that I have made in my Card.

### Deleting Cards

* As a logged in user, I want to be able to delete my Cards by clicking a Delete button associated with that said Card.
  * When Im on the `/decks/<int:deckId>/cards` page:
    * I can click "Delete" to permanently delete a Card that I have created.
      * So that when I am done with a card or when it is no longer applicable it may be deleted in an easy manner. 

Future (In Progress):

## Classes 

### Create a Class 

* As a logged in user, I want to be able to create new classes that will be grouping decks for a single topic. 
  * When I'm on the `/dashboard` page:
    * I will be able to create a new class through a modal.
      * The class will be used as the organizational way of grouping decks for studying later.

### Viewing a Class

* As a logged in user, I want to be able to view all the classes that I have created.
  * When I'm on the `/dashboard` page:
    * I can view the classes that I have created in the past.
      * So that I can read and interact with them and study the material that the classes were created for. 

### Updating Class

* As a logged in user, I want to be able to edit my class by clicking an Edit button associated with it from the dashboard. 
  * When I'm on the `/dashboard` page:
    * I can click "Edit" or the 3 dot icon to make permanent changes to the class that I have already created. 
      * So I can add and remove decks when new study material are needed or when decks become outdated.

### Deleting a Class

* As a logged in user, I want to be able to delete my classes by clicking a Delete button associated with the class.
  * When I'm on the `/dashboard` page:
    * I can click "Delete" or into a drop down menu with Delete or Remove to permanently remove a class that I have created. 
      * So that when I am studying, I can easily remove it and declutter my dashboard for classes. 



