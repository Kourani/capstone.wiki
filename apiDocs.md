## API Documentation

## USER AUTHENTICATION/AUTHORIZATION

### All endpoints that require authentication

All endpoints that require a current user to be logged in

* Request: endpoints that require authentication
* Error Response: Require authentication
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
    "errors": [
        "Unauthorized"
      ]
    }
    ```

### All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

* Request: endpoints that require proper authorization
* Error Response: Require proper authorization
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": [
         "Forbidden"
        ]
    }
    ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/auth/login
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "email": "john.smith@gmail.com",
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
        "email": "john.smith@gmail.com",
        "birthday": "12/12/01",
        "city": "San Francisco"
        "state": "California",
        "country": "United States of America",
        "about": I love Food,
        "favorites": "cat shop"
      }
    
    ```

* Error Response: Invalid credentials
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": [
           "credential : Email provided not found.",
          "password : No such user exists."
      ]
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
     {
       "errors": [
          "credential : This field is required.",
          "password : This field is required."
       ]
     }
    ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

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
      "email": "john.smith@gmail.com",
      "address": "555 Disney Lane",  
      "city": "San Francisco",
      "state": "California",
      "country": "United States of America",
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
        "email": "john.smith@gmail.com",
        "address": "555 Disney Lane",  
        "phoneNumber": 555 555-5555,
        "city": "San Francisco",
        "state": "California",
        "country": "United States of America",
      }
    ```

* Error response: User already exists with the specified email
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": [
         "credential : Email address is already in use."
      ]
    }
    ```

* Error response: Body validation errors
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": [
        "first_name": "This field is required",
        "last_name": "This field is required",
        "email": "This field is required",
        "password": "This field is required"
      ]
    }
    ```

## Businesses

### Get all Business

Returns all the Businesses

* Require Authentication: false
* Request
  * Method: GET
  * URL:/api/business
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Business ": [
        {
          "id": 1,
          "ownerId": 1,
          "name": "Cat Shop",
          "address": "609 Market St",
          "city": "San Francisco",
          "state": "California",
          "country": "United States of America",
          "description": "Home of the Cats",
          "imageUrl": "https://s.hdnux.com/photos/01/31/12/73/23375552/3/rawImage.jpg"
          "avgRating": 5 
        }
      ]
    }
    ```

### Get all businesses owned by the Current User

Returns all the businesses owned (created) by the current user.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/users/me/business
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Business": [
        {
          "id": 1,
          "ownerId": 1,
          "name": "Cat Shop",
          "address": "609 Market St",
          "city": "San Francisco",
          "state": "California",
          "country": "United States of America",
          "description": "Home of the Cats",
          "imageUrl": "https://s.hdnux.com/photos/01/31/12/73/23375552/3/rawImage.jpg"
          "avgRating": 5,
        }
      ]
    }
    ```

### Get details of a business from an id

Returns the details of a business specified by its id.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/business/:businessId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
     {
      "id": 1,
      "ownerId": 1,
      "name": "Cat Shop",
      "address": "609 Market St",
      "city": "San Francisco",
      "state": "California",
      "country": "United States of America",
      "description": "Home of the Cats",
      "imageUrl": "https://s.hdnux.com/photos/01/31/12/73/23375552/3/rawImage.jpg"
      "avgRating": 5,
      "numRatings": 10,
      "Products": [
        {
          "id": 1,
          "BusinessId": 1
          "name": "Swiss"
          "description": "Sweet, kind left unfed gets very angry"
          "price": 500
          "category": "Pets"
          "imageUrl": "https://s7d1.scene7.com/is/image/mcdonalds/DC_202006_0003_Cheeseburger_StraightBun_832x472:product-header-desktop?wid=830&hei=458&dpr=off"
        },
        {
          "id": 2,
          "BusinessId": 1,
          "name": "Emi",
          "description": "The most fluffiest cat",
          "price": 1000,
          "category": "Pets",
          "imageUrl": "https://s7d1.scene7.com/is/image/mcdonalds/DC_202002_8932_MediumFries_832x472:product-header-desktop?wid=830&hei=458&dpr=off"
        }
      ],
    }
    ```

* Error response: Couldn't find a business with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
     "message": "Business couldn't be found"
    }
    ```

### Create a Business

Creates and returns a new business.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/business
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "name": "Cat Shop",
      "address": "609 Market St",
      "city": "San Francisco",
      "state": "California",
      "country": "United States of America",
      "description": "Home of the cats",
      "imageUrl": "https://s.hdnux.com/photos/01/31/12/73/23375552/3/rawImage.jpg"
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
          "id": 1,
          "ownerId": 1,
          "address": "609 Market St",
          "city": "San Francisco",
          "state": "California",
          "country": "United States of America",
          "name": "Cat Shop",
          "description": "Home of the cats",
          "imageUrl": "https://s.hdnux.com/photos/01/31/12/73/23375552/3/rawImage.jpg"
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": [
        "name": "This field is required",
        "address": "This field is required",
        "city": "This field is required",
        "state": "This field is required",
        "country": "This field is required",
      ]
    }
    ```

### Edit a Business

Updates and returns an existing Business.

* Require Authentication: true
* Require proper authorization: Business must belong to the current user
* Request
  * Method: PUT  --- updates the entire resource
  * URL: /api/business/:businessId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
          "name": "Cat Shop",
          "address": "609 Market St",
          "city": "San Francisco",
          "state": "California",
          "country": "United States of America",
          "description": "Home of the cats",
          "imageUrl": "https://s.hdnux.com/photos/01/31/12/73/23375552/3/rawImage.jpg"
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
          "ownerId": 1,
          "name": "Cat Shop",
          "address": "609 Market St",
          "city": "San Francisco",
          "state": "California",
          "country": "United States of America",
          "description": "Home of the cats",
          "imageUrl": "https://s.hdnux.com/photos/01/31/12/73/23375552/3/rawImage.jpg"
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
     {
      "errors": [
        "name": "This field is required",
        "address": "This field is required",
        "city": "This field is required",
        "state": "This field is required",
        "country": "This field is required",
      ]
    }
    ```

* Error response: Couldn't find a business with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
     "message": "Business couldn't be found"
    }
    ```

### Delete a Business

Deletes an existing business.

* Require Authentication: true
* Require proper authorization: Business must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/business/:businessId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
    }
    ```

* Error response: Couldn't find a Business with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
     "message": "Business couldn't be found"
    }
    ```

##COMMENTS


### Get all Comments by a business's id

Returns all the comments that belong to a business specified by id.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/businesses/:businessId/comments
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Comments": [
         {
          "id": 1,
          "userId": 1,
          "businessId": 1,
          "comment": "The best fries around!",
          "rating": 5,
          "createdAt" 2021-11-19,
          "User": {
            "id": 1,
            "first_name": "John",
            "last_name": "Smith",
          },
        }
      ]
    }
    ```

* Error response: Couldn't find a Business with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Business couldn't be found",
    }
    ```

### Create a Comment for a Business based on the Business's id

Create and return a new comment for a Business specified by id.

* Require Authentication: true
* Request
  * Method: POST
  * URL: api/Business/:businessId/comments
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "comment": "The swiss cat I purchased is amazing",
      "rating": 5,
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "userId": 1,
      "businessId": 1,
      "comment": "The swiss cat",
      "rating": 5,
      "createdAt": 2021-11-11
    }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": [
        "Comment: This field is required",
        "Rating: This field is required",
      ]
    }
    ```

* Error response: Couldn't find a Business with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Business couldn't be found",
    }
    ```

* Error response: Comment from the current user already exists for the Business
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already has a comment for this business",
    }
    ```

### Update Comment for a Business based on the Business's id

Update and return a comment for a Business specified by id.

* Require Authentication: true
* Request
  * Method: PUT
  * URL: api/comments/:commentId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "comment": "The swiss",
      "rating": 5,
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "userId": 1,
      "businessId": 1,
      "comment": "The McChicken I ordered really hit the spot",
      "rating": 5,
      "createdAt": 2021-11-11
    }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": [
        "Comment: This field is required",
        "Rating: This field is required",
      ]
    }
    ```

### Delete a Comment

Delete an existing comment.

* Require Authentication: true
* Require proper authorization: Comment must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/comments/:commentId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
    }
    ```

* Error response: Couldn't find a Comment with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Comment couldn't be found",
    }
    ```

## PRODUCTS

### Get all Products for a Business by businessId

* Require Authentication: false
* Request
  * Method: GET
  * URL:/api/business/:businessId/products
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    "Products": [
        {
          "id": 1,
          "businessId": 1,
          "name": "swiss",
          "price": 3.20,
          "imageUrl": "https://s7d1.scene7.com/is/image/mcdonalds/DC_202006_0003_Cheeseburger_StraightBun_832x472:product-header-desktop?wid=830&hei=458&dpr=off"
        },
        {
          "id": 2,
          "businessId": 1,
          "name": "World Famous Fries",
          "imageUrl": "https://s7d1.scene7.com/is/image/mcdonalds/DC_202002_8932_MediumFries_832x472:product-header-desktop?wid=830&hei=458&dpr=off"
        }
      ],
    ```

### Get details of a product from an id

Returns the details of a product specified by its id.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/products/:product
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
     {
      "id": 1,
      "businessId": 1,
      "name": "McChicken",
      "imageUrl": "https://s7d1.scene7.com/is/image/mcdonalds/DC_201909_4314_McChicken_832x472:product-header-desktop?wid=830&hei=458&dpr=off"
    }
    ```

* Error response: Couldn't find a product with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
     "message": "Product couldn't be found"
    }
    ```

### Create a product for a Business based on Business Id

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/business/:businessId/products
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "name": "McChicken",
      "price": 3.50,
      "imageUrl": "https://s7d1.scene7.com/is/image/mcdonalds/DC_201909_4314_McChicken_832x472:product-header-desktop?wid=830&hei=458&dpr=off"
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "businessId": 1,
      "name": "McChicken",
      "description": "Savor the satisfying crunch of our juicy chicken patty, topped with shredded lettuce and just the right amount of creamy 
       mayonnaise, all served on a perfectly toasted bun.",
      "price": 3.50,
      "imageUrl": "https://s7d1.scene7.com/is/image/mcdonalds/DC_201909_4314_McChicken_832x472:product-header-desktop?wid=830&hei=458&dpr=off"
    }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": [
        "name: This field is required",
        "description: This field is required",
        "price: This field is required",
        "category: This field is required",
      ]
    }
    ```

* Error response: Couldn't find a Business with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Business couldn't be found"
    }
    ```

### Update a Product by productId

* Request
  * Method: PUT
  * URL:/api/products/:productId 
  * Body: 

    ```json
     {
      "name": "McChicken",
      "description": "Savor the satisfying crunch of our juicy chicken patty, topped with shredded lettuce and just the right amount of creamy 
       mayonnaise, all served on a perfectly toasted bun.",
      "price": 3.50,
      "imageUrl": "https://s7d1.scene7.com/is/image/mcdonalds/DC_201909_4314_McChicken_832x472:product-header-desktop?wid=830&hei=458&dpr=off"
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "businessId": 1,
      "name": "McChicken",
      "description": "Savor the satisfying crunch of our juicy chicken patty, topped with shredded lettuce and just the right amount of creamy 
       mayonnaise, all served on a perfectly toasted bun.",
      "price": 3.50,
      "category": "Chicken and Fish Sandwiches",
      "dietary": "",
      "imageUrl": "https://s7d1.scene7.com/is/image/mcdonalds/DC_201909_4314_McChicken_832x472:product-header-desktop?wid=830&hei=458&dpr=off"
    }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": [
        "name: This field is required",
        "description: This field is required",
        "price: This field is required",
        "category: This field is required",
      ]
    }

### Delete a Product by productId

* Require Authentication: true
* Require proper authorization: Product must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/products/:productId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
    }
    ```

* Error response: Couldn't find a product with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
     "message": "Product couldn't be found"
    }
    ```





