## API Documentation

## USER AUTHENTICATION/AUTHORIZATION

### All endpoints that require authentication

All endpoints that require a current user to be logged in will be decorated with @login_required 

### All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

* Request: endpoints that require proper authorization
* Error Response: Require proper authorization
  * Status Code: 403
  * Body:

    ```
    return {
        "message": "Unauthorized User",
        "Status Code": 403
    } 
    ```

### Get the Current User

Returns the information about the current user that is logged in.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/users/
  * Body: none

* Successful Response
  * Status Code: 200
  * Body:

    ```
    {
      "id": 1,
      "first_name": "Demo",
      "last_lame": "Lition",
      "email": "demo@aa.io",
      "decks": [],
      "cards": []
    }
    ```

### Log In a User

Logs in a current user with valid credentials

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/auth/login
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "email": "demo@aa.io",
      "password": "password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "first_name": "Demo",
      "last_lame": "Lition",
      "email": "demo@aa.io",
      "decks": [],
      "cards": []
    }
    ```

* Error Response: Invalid credentials
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Invalid credentials",
      "statusCode": 401
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "email": "Enter your E-mail",
        "password": "Enter your Password"
      }
    }
    ```

### Sign Up a User

Creates a new user, logs them in as the current user

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/auth/signup
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "first_name": "John",
      "last_name": "Smith",
      "email": "john.smith@aa.io",
      "password": "password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "first_name": "John",
      "last_name": "Smith",
      "email": "john.smith@aa.io",
      "token": ""
    }
    ```

* Error response: User already exists with the specified email
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "email": "Email address is already in use."
      }
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "email": "Invalid email",
        "email": "Email address is already in use.",
        "first_name": "First name must be between 2 - 50 chars",
        "last_name": "Last name must be between 2 - 50 chars",
        "password": "The entered passwords don't match!"
      }
    }
    ```

## Decks

### Get all Decks

Returns all the decks.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/decks
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "decks": []
    }
    ```

### Get all Decks owned by the Current User

Returns all the decks owned (created) by the current user.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/decks/current_user
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "decks": []
    }
    ```

### Get a Deck from an Id

Returns the details of a deck specified by its id.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/decks/:deckId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
       "id": 1,
       "class_id": "",
       "owner_id": 1,
       "name": "Slayer",
       "cards": []
    }
    ```

### Create a Deck

Creates and returns a New Deck.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/decks/new
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "name": "New Deck",
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 5,
      "name": "New Deck",
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
        "name": "Deck names should be between 2 - 50 chars",
      }
    }
    ```

### Edit a Deck

Updates and returns an existing Deck.

* Require Authentication: true
* Require proper authorization: Deck must belong to the current user
* Request
  * Method: PUT
  * URL: /api/decks/:deckId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "name": "Update New Deck",
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 5,
      "name": "Update New Deck",
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
        "name": "Deck names should be between 2 - 50 chars",
      }
    }
    ```

* Error response: Couldn't find a Deck with the specified Id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Deck couldn't be found",
      "statusCode": 404
    }
    ```

### Delete a Deck

Deletes an existing Deck.

* Require Authentication: true
* Require proper authorization: Deck must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/decks/:deckId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find a Deck with the specified Id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Deck couldn't be found",
      "statusCode": 404
    }
    ```

## Cards - work in progress...tbc...

### Get all Cards

Returns all the Cards.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/cards
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "cards": []
    }
    ```

### Get all Cards owned by the Current User

Returns all the cards owned (created) by the current user.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/cards/current_user
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "cards": []
    }
    ```

### Get a Card from an Id

Returns the details of a Card specified by its Id.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/cards/:cardId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
       "id": 1,
       "class_id": "",
       "owner_id": 1,
       "name": "Slayer",
       "cards": []
    }
    ```

### Create a Card

Creates and returns a New Card.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/cards/new
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "name": "New Card",
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 5,
      "name": "New Deck",
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
        "name": "Deck names should be between 2 - 50 chars",
      }
    }
    ```

### Edit a Card

Updates and returns an existing Card.

* Require Authentication: true
* Require proper authorization: Card must belong to the current user
* Request
  * Method: PUT
  * URL: /api/decks/:deckId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "name": "Update New Deck",
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 5,
      "name": "Update New Deck",
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
        "name": "Deck names should be between 2 - 50 chars",
      }
    }
    ```

* Error response: Couldn't find a Deck with the specified Id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Deck couldn't be found",
      "statusCode": 404
    }
    ```

### Delete a Card

Deletes an existing Card.

* Require Authentication: true
* Require proper authorization: Card must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/decks/:deckId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find a Deck with the specified Id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Card couldn't be found",
      "statusCode": 404
    }
    ```

