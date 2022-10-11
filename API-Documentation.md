## User Authentication/Authorization
### All endpoints that require authentication and a current user to be logged in.
- Request: Endpoints that require authentication
- Error Response: Require authentication
  - Status Code: 401
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Authentication required",
      "status_code": 401
    }
    ```
### All endpoints that require proper authorization and the correct user role(s) or permission(s)
- Request: endpoints that require proper authorization
- Error Response: Require proper authorization
  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Forbidden",
      "status_code": 403
    }
    ```


## User
### Get the Current User
Returns the information about the current user that is logged in.

- Require Authentication: True
- Request
  - Method: GET
  - URL: /api/session
  - Body: none

- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "id": 1,
      "first_name": "John",
      "last_name": "Smith",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith"
    }
    ```
### Log in a User
Logs in a current user with valid credentials and returns the current user's information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/session
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "credential": "john.smith@gmail.com",
      "password": "secret password"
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
      "username": "JohnSmith",
      "token": ""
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
      "status_code": 401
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
      "status_code": 400,
      "errors": {
        "credential": "Email is required",
        "password": "Password is required"
      }
    }
    ```
### Sign Up a User
Creates a new user, logs them in as the current user, and returns the current
user's information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/users
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "first_name": "John",
      "last_name": "Smith",
      "email": "john.smith@gmail.com",
      "password": "secret password"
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
      "status_code": 403,
      "errors": {
        "email": "User with that email already exists"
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
      "status_code": 400,
      "errors": {
        "email": "Invalid email",
        "first_name": "First Name is required",
        "last_name": "Last Name is required"
      }
    }
    ```


## Businesses
### Get all Businesses
Returns all of the current businesses.

- Require Authentication: False
- Request 
  - Method: GET
  - URL: /api/businesses
  - Body: None
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "Businesses": [
        {
          "id": 1,
          "owner_id": 1,
          "name": "The JAMB",
          "address": "86 Task Lane",
          "city": "Harbor City",
          "state": "California",
          "country": "United States of America",
          "zipcode": "98675",
          "lat": 33.8121,
          "lng": 117.9190,
          "description": "Jam out with a piece of lamb",
          "price_range": 4,
          "phone_number": "123-456-7890",
          "website": "business.url",
          "avg_rating": 4.5,
          "preview_image": "image.url"
          "created_at": "2022-10-10 22:33:44",
          "updated_at": "2022-10-10 22:33:44"
        }
      ]
    }
    ```
### Get all Businesses Owned by the Current User
Returns all of the businesses created by the current user.

- Require Authentication: True
- Request
  - Method: GET
  - URL: /api/businesses/current
  - Body: None
- Successful Response
  - Status Code: 200
  - Headers: Content-Type: application/json
  - Body: 
    ```json
    {
      "Businesses": [
        {
          "id": 1,
          "owner_id": 1,
          "name": "The JAMB",
          "address": "86 Task Lane",
          "city": "Harbor City",
          "state": "California",
          "country": "United States of America",
          "zipcode": "98675",
          "lat": 33.8121,
          "lng": 117.9190,
          "description": "Jam out with a piece of lamb",
          "price_range": 4,
          "phone_number": "123-456-7890",
          "website": "business.url",
          "avg_rating": 4.5,
          "preview_image": "image.url",
          "Business_Images": [
            {
               "id": 1,
               "url": "image.url",
               "preview": true
             }
           ],
          "created_at": "2022-10-10 22:33:44",
          "updated_at": "2022-10-10 22:33:44"
        }
      ]
    }
    ```
### Get Details of a Business from an id
Returns the details of a business specified by its id.

- Require Authentication: False
- Request 
  - Method: GET
  - URL: /api/businesses/<int:business_id>
  - Body: None
-Successful Response
  - Status Code: 200
  - Headers: 
    - Content-Type: application/json
  - Body: 
  ```json
  {
    "id": 1,
    "owner_id": 1,
    "name": "The JAMB",
    "address": "86 Task Lane",
    "city": "Harbor City",
    "state": "California",
    "country": "United States of America",
    "zipcode": "98675",
    "lat": 33.8121,
    "lng": 117.9190,
    "description": "Jam out with a piece of lamb",
    "price_range": 4,
    "phone_number": "123-456-7890",
    "website": "business.url",
    "avg_rating": 4.5,
    "Business_Images": [
      {
        "id": 1,
        "url": "image.url",
        "preview": true
       }
     ],
    "Owner": {
       "id": 1,
       "first_name": "John",
       "last_name": "Smith"
     }
  }
  ```
- Error Response: Couldn't find Business with the Specified id
  - Status Code: 404
  - Headers: 
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Business couldn't be found.",
      "status_code": 404
    }
    ```

### Create a Business
Creates and returns a new business.

- Require Authentication: True
- Request: 
  - Method: POST
  - URL: /api/businesses
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "name": "The JAMB",
      "address": "86 Task Lane",
      "city": "Harbor City",
      "state": "California",
      "country": "United States of America",
      "zipcode": "98675",
      "description": "Jam out with a piece of lamb",
      "price_range": 4,
      "phone_number": "123-456-7890",
      "website": "business.url",
    }
    ```
- Successful Response
  - Status Code: 201
  - Headers: 
    - Content-Type: application/json
  - Body:
    ```json
    {
      "id": 1,
      "owner_id": "1",
      "name": "The JAMB",
      "address": "86 Task Lane",
      "city": "Harbor City",
      "state": "California",
      "country": "United States of America",
      "zipcode": "98675",
      "description": "Jam out with a piece of lamb",
      "price_range": 4,
      "phone_number": "123-456-7890",
      "website": "business.url",
      "created_at": "2022-10-10 22:33:44",
      "updated_at": "2022-10-10 22:33:44"
    }
    ```
- Error Response: Body Validation Error
  - Status Code: 400
  - Headers: 
    - Content-Type: application/json
  - Body: 
    ```json
    {
      "message": "Validation Error",
      "staus_code": 400,
      "errors": {
         "name": "Name of business is required.",
         "address": "Address is required.",
         "city": "City is required.",
         "state": "State is required.",
         "country": "Country is required.",
         "zipcode": "Zip code is required.",
         "description": "Description is required.",
         "price_range": "Price range is required.",
         "phone_number": "Business phone number is required.",
         "website": "Business website is required."
       }
    }
    ```

## Searches / Filters

## Reviews

## Images
