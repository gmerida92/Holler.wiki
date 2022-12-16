## API Documentation

- [Feature 0 User](#Feature0)
- [Feature 1 Business](#Feature1)
- [Feature 2 Reviews](#Feature2)
- [Feature 3 Business Attributes](#Feature3)
- [Feature 4 Business Hours](#Feature4)
- [Feature 5 Business Categories](#Feature5)
- [Feature 6 Images](#Feature6)

<a name="Feature0"/>

## FEATURE 0: USER AUTHORIZATION

### All endpoints that require authentication

All endpoints that require a current user to be logged in.

- Request: endpoints that require authentication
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


### All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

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


### Get the Current Session User

Returns the information about the current user that is logged in.

- Require Authentication: true
- Request

  - Method: GET
  - URL: 
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
    }
    ```


### Log In a User

Logs in a valid user with valid credentials and returns the session user information.

- Require Authentication: false
- Request

  - Method: POST
  - URL: /api/users/login
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "credential": "john.smith@gmail.com",
        "password": "secret password"
    }
    ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
    }
    ```

- Error Response: Invalid credentials

  - Status Code: 401
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "message": "Invalid credential",
        "statusCode": 401
    }
    ```

- Error response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "message": "Validation error",
        "statusCode": 401,
        "errors": {
            "credential": "Email or username is required",
            "password": "Password is required"
        }
    }
    ```


### Sign Up a User

Creates a new user, logs them in as the session user, and returns the session user's information.

- Require Authentication: false
- Request

  - Method: POST
  - URL:
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
    }
    ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
    }
    ```

- Error response: User already exists with the specified email

  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "message": "User already exists",
        "statusCode": 403,
        "errors": {
            "email": "User with that email already exists"
        }
    }
    ```

- Error response: User already exists with the specified profile name

  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "message": "User already exists",
        "statusCode": 403,
        "errors": {
            "username": "User with that username already exists"
        }
    }
    ```

- Error response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "message": "Validation error",
        "statusCode": 400,
        "errors": {
            "email": "Invalid email",
            "username": "Username is required",
            "first_name": "First Name is required",
            "last_name": "Last Name is required"
        }
    }
    ```


### Get details of a User based on an id

Returns the details of a user specified by its id. 

- Require Authentication: False
- Request

  - Method: GET
  - URL: 
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
    }
    ```
- Error response: Couldn't find a User with the specified id
  
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "message": "User couldn't be found",
        "statusCode": 404
    }
    ```



<a name="Feature1"/>

## FEATURE 1: BUSINESS


<a name="Feature2"/>
<a name="Feature3"/>
<a name="Feature4"/>
<a name="Feature5"/>
<a name="Feature6"/>