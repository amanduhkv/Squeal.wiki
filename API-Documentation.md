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
      "statusCode": 401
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
      "statusCode": 403
    }
    ```


## User
### Get the Current User
Returns the information about the current user that is logged in.

* Require Authentication: True
* Request
  * Method: GET
  * URL: /api/session
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith"
    }
    ```

## Businesses

## Reviews

## Saved Businesses

## Images