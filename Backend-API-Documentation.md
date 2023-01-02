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
  - URL: /api/users/mysession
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
        "profile_name": "John S.",
        "email": "john.smith@gmail.com",
        "password": "secret password",
        "profile_image": "url"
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
        "id": 1,
        "first_name": "John",
        "last_name": "Smith",
        "profile_name": "John S.",
        "email": "john.smith@gmail.com",
        "password": "secret password",
        "profile_image": "url"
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

- Error Response: Body validation errors
  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "message": "Validation error",
        "statusCode": 401,
        "errors": {
            "credential": "Email is required",
            "password": "Password is required"
        }
    }
    ```


### Sign Up a User

Creates a new user, logs them in as the session user, and returns the session user's information.

- Require Authentication: false

- Request
  - Method: POST
  - URL: /api/signup
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "first_name": "John",
        "last_name": "Smith",
        "email": "john.smith@gmail.com",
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
        "id": 1,
        "first_name": "John",
        "last_name": "Smith",
        "profile_name": "John S.",
        "email": "john.smith@gmail.com",
        "password": "secret password",
        "profile_image": "url"
    }
    ```

- Error Response: User already exists with the specified email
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

- Error Response: Body validation errors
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
            "first_name": "First Name is required",
            "last_name": "Last Name is required",
            "password": "Password is required"
        }
    }
    ```


### Get details of a User based on an id

Returns the details of a user specified by its id. 

- Require Authentication: false

- Request
  - Method: GET
  - URL: /api/users/:id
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
        "profile_name": "John S.",
        "biography": "I am really cool",
        "location": "Los Angeles, CA",
        "review_count": 0,
        "profile_image": "url",
        "created_at": "2021-11-19 20:39:36",
        "updated_at": "2021-11-19 20:39:36"
    }
    ```

- Error Response: Couldn't find a User with the specified id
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


### Edit a User

Updates and returns an existing user.

- Require Authentications: true
- Require proper authorization: User must belong to the current user

- Request
  - Method: PUT
  - URL: /api/users/:userid
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "first_name": "John",
        "last_name": "Smith",
        "biography": "I am really cool",
        "location": "Los Angeles, CA",
        "profile_image": "url",
    }
    ```

- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "first_name": "John",
        "last_name": "Smith",
        "profile_name": "John S.",
        "biography": "I am really cool",
        "location": "Los Angeles, CA",
        "review_count": 0,
        "profile_image": "url",
        "created_at": "2021-11-19 20:39:36",
        "updated_at": "2021-11-19 20:39:36"
    }
    ```

- Error Response: Body validation error
  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "message": "Validation Error",
        "statusCode": 400,
        "errors": {
            "first_name": "First Name is required",
            "last_name": "Last Name is required",
            "biography": "Biography is required",
            "location": "Location is required",
            "profile_image": "Profile Image is required"
        }
    }  
    ```

- Error Response: Couldn't find a User with the specified id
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


### Delete a User

Deletes an existing user.

- Require Authentication: true
- Require proper authorization: User must belong to the current user

- Request
  - Method: DELETE
  - URL: /api/users/:id
  - Body: none

- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
    
    ```json
    {
        "message": "Successfully deleted",
        "statusCode": 200
    }
    ```

- Error Response: Couldn't find a User with the specified id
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

### Get all Businesses

Returns all businesses.

- Require Authentication: false

- Request
  - Method: GET
  - URL: /api/businesses
  - Body: none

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
                "user_id": 1,
                "name": "Starbucks",
                "address": "2355 E Colorado Blvd",
                "address_2": null,
                "city": "Pasadena",
                "state": "California",
                "postal_code": 91107,
                "country": "United States of America",
                "phone": "626-744-2615",
                "web_address": "starbucks.com",
                "is_open": true,
                "latitude": 34.147630,
                "longitude": -118.101799,
                "description": "Best place to get coffee.",
                "created_at": "2021-11-19 20:39:36",
                "updated_at": "2021-11-19 20:39:36",
                "stars": 4.00,
                "review_count": 25,
                "Images": [
                    {
                        "id": 1,
                        "business_id": 1,
                        "image_url": "url"
                    },
                ]
            },
        ]
    }
    ```


### Get all Businesses owned by the Current Session User

Returns all the businesses created by the current user.

- Require Authentication: true

- Request
  - Method: GET
  - URL:/api/users/mysession/businesses
  - Body: none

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
                "user_id": 1,
                "name": "Starbucks",
                "address": "2355 E Colorado Blvd",
                "address_2": null,
                "city": "Pasadena",
                "state": "California",
                "postal_code": 91107,
                "country": "United States of America",
                "phone": "626-744-2615",
                "web_address": "starbucks.com",
                "is_open": true,
                "latitude": 34.147630,
                "longitude": -118.101799,
                "description": "Best place to get coffee.",
                "created_at": "2021-11-19 20:39:36",
                "updated_at": "2021-11-19 20:39:36",
                "stars": 4.00,
                "review_count": 25,
                "Images": [
                    {
                        "id": 1,
                        "business_id": 1,
                        "image_url": "url"
                    },
                ]
            },
        ]
    }
    ```


### Get all Businesses by User id

Returns all the businesses from a user.

- Require Authentication: false

- Request
  - Method: GET
  - URL: /api/users/:userid/businesses
  - Body: none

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
                "user_id": 1,
                "name": "Starbucks",
                "address": "2355 E Colorado Blvd",
                "address_2": null,
                "city": "Pasadena",
                "state": "California",
                "postal_code": 91107,
                "country": "United States of America",
                "phone": "626-744-2615",
                "web_address": "starbucks.com",
                "is_open": true,
                "latitude": 34.147630,
                "longitude": -118.101799,
                "description": "Best place to get coffee.",
                "created_at": "2021-11-19 20:39:36",
                "updated_at": "2021-11-19 20:39:36",
                "stars": 4.00,
                "review_count": 25,
                "Owner": {
                    "id": 1,
                    "first_name": "John",
                    "last_name": "Smith",
                    "profile_name": "John S.",
                    "profile_image": "url"
                },
                "Images": [
                    {
                        "id": 1,
                        "business_id": 1,
                        "image_url": "url"
                    },
                ]
            },
        ]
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


### Get details of a Business from an Id

Returns the details of a business specified by its id.

- Require Authentication: false

- Request
  - Method: GET
  - URL: /api/businesses/:businessid
  - Body: none

- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "id": 1,
        "user_id": 1,
        "name": "Starbucks",
        "address": "2355 E Colorado Blvd",
        "address_2": null,
        "city": "Pasadena",
        "state": "California",
        "postal_code": 91107,
        "country": "United States of America",
        "phone": "626-744-2615",
        "web_address": "starbucks.com",
        "is_open": true,
        "latitude": 34.147630,
        "longitude": -118.101799,
        "description": "Best place to get coffee.",
        "created_at": "2021-11-19 20:39:36",
        "updated_at": "2021-11-19 20:39:36",
        "stars": 4.00,
        "review_count": 25,
        "Owner": {
            "id": 1,
            "first_name": "John",
            "last_name": "Smith",
            "profile_name": "John S.",
            "profile_image": "url"
        },
        "Images": [
            {
                "id": 1,
                "business_id": 1,
                "image_url": "url"
            },
        ]
    }   
    ```

- Error response: Couldn't find a business with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "message": "Business couldn't be found",
        "statusCode": 404
    }
    ```


### Create a Business based on the businesses id

Creates and returns a new business.

- Require Authentication: true

- Request
  - Method: POST
  - URL: /api/businesses/:businessid
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "name": "Starbucks",
        "address": "7040 Sepulveda Blvd",
        "address_2": null,
        "city": "Van Nuys",
        "state": "California",
        "postal_code": 91405,
        "country": "United States of America",
        "phone": "818-524-1080",
        "web_address": "starbucks.com",
        "is_open": true,
        "latitude": 34.198531,
        "longitude": -118.465363,
        "description": "Better place for coffee"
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
        "user_id": 1,
        "name": "Starbucks",
        "address": "7040 Sepulveda Blvd",
        "address_2": null,
        "city": "Van Nuys",
        "state": "California",
        "postal_code": 91405,
        "country": "United States of America",
        "phone": "818-524-1080",
        "web_address": "starbucks.com",
        "is_open": true,
        "latitude": 34.198531,
        "longitude": -118.465363,
        "description": "Better place for coffee",
        "created_at": "2021-11-19 20:39:36",
        "updated_at": "2021-11-19 20:39:36"
    }
    ```

- Error Response: Body validation error
  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "message": "Validation Error",
        "statusCode": 400,
        "errors": {
            "name": "Name is required",
            "address": "Address is required",
            "city": "City is required",
            "state": "State is required",
            "postal_code": "Postal code is required",
            "country": "Country is required",
            "phone": "Phone number is required",
            "is_open": "Open status is required",
            "latitude": "Latitude is not valid",
            "longitude": "Longitude is not valid",
            "description": "Description is required"
        }
    }
    ```


### Add an Image to a Business based on the Businesses id

Create and return new image for a business specified by id.

- Require Authentication: true
- Require proper authorization: Business must belong to the current user

- Request
  - Method: POST
  - URL: /api/businesses/:businessid/images
  - Headers:
    - Content-Type: application/json
  - Body:
    
    ```json
    {
        "image_url": "url",
        "caption": "The food.",
        "label": "Food",
        "type": "Business"
    }
    ```

- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "id": 1,
        "user_id": 1,
        "business_id": 1,
        "review_id": null,
        "image_url": "url",
        "caption": "The food.",
        "label": "Food",
        "type": "Business"
    }
    ```

- Error response: Couldn't find a business with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "message": "Business couldn't be found",
        "statusCode": 404
    }
    ```


### Edit a Business

Updates and returns an existing business.

- Require Authentication: true
- Require proper authorization: Business must belong to the current user

- Request
  - Method: PUT
  - URL: /api/businesses/:businessid
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "name": "Starbucks",
        "address": "7040 Sepulveda Blvd",
        "address_2": null,
        "city": "Van Nuys",
        "state": "California",
        "postal_code": 91405,
        "country": "United States of America",
        "phone": "818-524-1080",
        "web_address": "starbucks.com",
        "is_open": true,
        "latitude": 34.198531,
        "longitude": -118.465363,
        "description": "Better place for coffee"
    }
    ```

- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "id": 1,
        "user_id": 1,
        "name": "Starbucks",
        "address": "7040 Sepulveda Blvd",
        "address_2": null,
        "city": "Van Nuys",
        "state": "California",
        "postal_code": 91405,
        "country": "United States of America",
        "phone": "818-524-1080",
        "web_address": "starbucks.com",
        "is_open": true,
        "latitude": 34.198531,
        "longitude": -118.465363,
        "description": "Better place for coffee",
        "created_at": "2021-11-19 20:39:36",
        "updated_at": "2021-11-19 20:39:36"
    }
    ```

- Error Response: Body validation error
  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "message": "Validation Error",
        "statusCode": 400,
        "errors": {
            "name": "Name is required",
            "address": "Address is required",
            "city": "City is required",
            "state": "State is required",
            "postal_code": "Postal code is required",
            "country": "Country is required",
            "phone": "Phone number is required",
            "is_open": "Open status is required",
            "latitude": "Latitude is not valid",
            "longitude": "Longitude is not valid",
            "description": "Description is required"
        }
    }
    ```

- Error response: Couldn't find a Business with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "message": "Business couldn't be found",
        "statusCode": 404
    }
    ```


### Delete a Business

Deletes an existing business.

- Require Authentication: true
- Require proper authorization: Business must belong to the current user

- Request
  - Method: DELETE
  - URL: /api/businesses/:businessid
  - Body: none

- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "message": "Successfully deleted",
        "statusCode": 200
    }
    ```

- Error response: Couldn't find a Business with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "message": "Business couldn't be found",
        "statusCode": 404
    }
    ```


<a name="Feature2"/>

## FEATURE 2: REVIEWS

### Get all Reviews by the Current User

Returns all the reviews created by the current user.

- Require Authentication: true

- Request
  - Method: GET
  - URL: /api/users/mysession/reviews
  - Body: none

- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
    
    ```json
    {
        "Reviews": [
            {
                "id": 1,
                "business_id": 1
                "user_id": 1,
                "stars": 3,
                "review": "This place rocks. Amazing service",
                "created_at": "2021-11-19 20:39:36",
                "updated_at": "2021-11-19 20:39:36",
                "Owner": {
                    "id": 1,
                    "first_name": "John",
                    "last_name": "Smith",
                    "profile_name": "John S.",
                    "profile_image": "url",
                    "review_count": 1,
                    "created_at": "2021-11-19 20:39:36",
                },
                "Business": {
                    "id": 1,
                    "user_id": 1,
                    "name": "Starbucks",
                    "address": "2355 E Colorado Blvd",
                    "city": "Pasedena",
                    "state": "California"
                    "postal_code": 91107,
                },
                "Images": [
                    {
                        "id": 1,
                        "user_id": 1,
                        "business_id": 1,
                        "review_id": 1,
                        "caption": "The Food.",
                        "label": "Food",
                        "type": "Review"
                    },
                ]
            },   
        ]
    }   
    ```

### Get all Reviews by the User id

Returns all the reviews specified by a user id.

- Require Authentication: false

- Request
  - Method: GET
  - URL:/api/users/:userid/reviews
  - Body: none

- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
    
    ```json
    {
        "Reviews": [
            {
                "id": 1,
                "business_id": 1
                "user_id": 1,
                "stars": 3,
                "review": "This place rocks. Amazing service",
                "created_at": "2021-11-19 20:39:36",
                "updated_at": "2021-11-19 20:39:36",
                "Owner": {
                    "id": 1,
                    "first_name": "John",
                    "last_name": "Smith",
                    "profile_name": "John S.",
                    "profile_image": "url",
                    "review_count": 1,
                    "created_at": "2021-11-19 20:39:36",
                },
                "Business": {
                    "id": 1,
                    "user_id": 1,
                    "name": "Starbucks",
                    "address": "2355 E Colorado Blvd",
                    "city": "Pasedena",
                    "state": "California"
                    "postal_code": 91107,
                },
                "Images": [
                    {
                        "id": 1,
                        "user_id": 1,
                        "business_id": 1,
                        "review_id": 1,
                        "caption": "The Food.",
                        "label": "Food",
                        "type": "Review"
                    },
                ]
            },   
        ]
    } 
    ```

- Error response: Couldn't find user with the specified id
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


### Get all Reviews by a Businesses id

Returns all the reviews specified by a business id.

- Require Authentication: false

- Request
  - Method: GET
  - URL: /api/businesses/:businessid/reviews
  - Body: none

- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "Reviews": [
            {
                "id": 1,
                "business_id": 1
                "user_id": 1,
                "stars": 3,
                "review": "This place rocks. Amazing service",
                "created_at": "2021-11-19 20:39:36",
                "updated_at": "2021-11-19 20:39:36",
                "Owner": {
                    "id": 1,
                    "first_name": "John",
                    "last_name": "Smith",
                    "profile_name": "John S.",
                    "profile_image": "url",
                    "review_count": 1,
                    "created_at": "2021-11-19 20:39:36",
                },
                "Business": {
                    "id": 1,
                    "user_id": 1,
                    "name": "Starbucks",
                    "address": "2355 E Colorado Blvd",
                    "city": "Pasedena",
                    "state": "California",
                    "postal_code": 91107,
                },
                "Images": [
                    {
                        "id": 1,
                        "user_id": 1,
                        "business_id": 1,
                        "review_id": 1,
                        "caption": "The Food.",
                        "label": "Food",
                        "type": "Review"
                    },
                ]
            },   
        ]
    }
    ```

- Error response: Couldn't find business with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "message": "Business couldn't be found",
        "statusCode": 404
    }
    ```


### Get details of a Review from an id

Returns the details of a review specified by its id.

- Require Authentication: false

- Request
  - Methods: GET
  - URL: /api/reviews/:reviewid
  - Body: none

- Successful Response
  - Status Code: 200,
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "id": 1,
        "business_id": 1
        "user_id": 1,
        "stars": 3,
        "review": "This place rocks. Amazing service",
        "created_at": "2021-11-19 20:39:36",
        "updated_at": "2021-11-19 20:39:36",
        "Owner": {
            "id": 1,
            "first_name": "John",
            "last_name": "Smith",
            "profile_name": "John S.",
            "profile_image": "url",
            "review_count": 1,
            "created_at": "2021-11-19 20:39:36",
        },
        "Business": {
            "id": 1,
            "user_id": 1,
            "name": "Starbucks",
            "address": "2355 E Colorado Blvd",
            "city": "Pasedena",
            "state": "California",
            "postal_code": 91107,
        },
        "Images": [
            {
                "id": 1,
                "user_id": 1,
                "business_id": 1,
                "review_id": 1,
                "caption": "The Food.",
                "label": "Food",
                "type": "Review"
            },
        ]
    }
    ```

- Error Response: Couldn't find a Review with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "message": "Review couldn't be found",
        "statusCode": 404
    }
    ```


### Create a Review for a Business based on the Businesses id

Create and return a new review for a business specified by id.

-Require Authentication: true

- Request
  - Method: POST
  - URL: /api/businesses/:businessid/reviews
  - Body:

    ```json
    {
        "stars": 3,
        "review": "This place rocks. Amazing service"
    }
    ```

- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "id": 1,
        "business_id": 1,
        "user_id": 1,
        "stars": 3,
        "review": "This place rocks. Amazing service",
        "created_at": "2021-11-19 20:39:36",
        "updated_at": "2021-11-19 20:39:36"
    }
    ```

- Error Response: Body validation errors
  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "message": "Validation Error",
        "statusCode": 400,
        "errors": {
            "stars": "Stars must be an integer between 1 and 5",
            "review": "Review is required"
        }
    }
    ```

- Error response: Couldn't find a business with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "message": "Business couldn't be found",
        "statusCode": 404
    }
    ```


### Add an Image to a Review based on the Reviews id

Create and return a new image for a review specified by id

- Require Authentication: true
- Require proper authorization: Review must belong to the current user

- Request
  - Method: POST
  - URL: /api/reviews/:reviewid/images
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "image_url": "url",
        "caption": "My Plate.",
        "label": "Food",
        "type": "Review"
    }
    ```

- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
    
    ```json
    {
        "id": 1,
        "user_id": 1,
        "business_id": 1,
        "review_id": 1,
        "image_url": "url",
        "caption": "The food.",
        "label": "Food",
        "type": "Review"
    }
    ```

- Error response: Couldn't find a Review with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
        "message": "Review couldn't be found",
        "statusCode": 404
    }
    ```


### Edit a Review

Updates and returns an existing review.

- Require Authentication: true
- Require proper authorization: Review must belong to the current user

- Request
  - Method: PUT
  - URL: /api/reviews/:reviewid
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
        "stars": 4,
        "review": "This place is amazing and the best."
    }
    ```

- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
        "id": 1,
        "business_id": 1,
        "user_id": 1,
        "stars": 4,
        "review": "This place is amazing and the best",
        "created_at": "2021-11-19 20:39:36",
        "updated_at": "2021-11-19 20:39:36"
    }
    ```

- Error response: Body validation error
  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
        "message": "Validation Error",
        "statusCode": 400,
        "errors": {
            "stars": "Stars must be an integer between 1 and 5",
            "review": "Review is required"
        }
    }
    ```

- Error response: Couldn't find a Review with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
        "message": "Review couldn't be found",
        "statusCode": 404
    }
    ```


### Delete a Review

Deletes an existing review.

- Require Authentication: true
- Require proper authorization: Review must belong to the current user

- Request
  - Method: DELETE
  - URL: /api/reviews/:reviewid
  - Body: none

- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
        "message": "Successfully deleted",
        "statusCode": 200
    }
    ```

- Error response: Couldn't find a Review with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
        "message": "Review couldn't be found",
        "statusCode": 404
    }
    ```

<a name="Feature3"/>

## FEATURE 3: BUSINESS ATTRIBUTES

### Get all Business Attributes by a Businesses id

Returns all the business attributes that belong to a business specified by id.

- Require Authentication: false

- Request
  - Method: GET
  - URL: /api/businesses/:businessid/businessattributes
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

- Error response: Couldn't find a business with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
    }
    ```
 

### Create Business Attributes for a Business based on the Businesses id

Create and return new business attributes for a business specified by id.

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
  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
    }
    ```

- Error Response: Body validation errors
  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
    }
    ```

- Error Response: Couldn't find a business with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
    }
    ```


### Edit Business Attributes for a Business based on the Businesses id

Update and return existing business attributes.

- Require Authentication: false
- Require proper authorization: Business Attributes must belong to the business

- Request
  - Method: PUT
  - URL:
  - Headers:
    -Content-Type: application/json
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

- Error Response: Body validation errors
  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
    }
    ```

- Error Response: Couldn't find a Business with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
    }
    ```

<a name="Feature4"/>

## FEATURE 4: BUSINESS HOURS

### Get all Business Hours by a Businesses id

Returns all the business hours that belong to a business specified by id.

- Require Authentication: false

- Request
  - Method: GET
  - URL: /api/businesses/:businessid/businesshours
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

- Error response: Couldn't find a business with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
    }
    ```
### Create Business Hours for a Business based on the Businesses id

Create and return new business hours for a business specified by id.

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
  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
    }
    ```

- Error Response: Body validation errors
  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
    }
    ```

- Error Response: Couldn't find a business with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
    }
    ```


### Edit Business Hours for a Business based on the Businesses id

Update and return existing business hours.

- Require Authentication: false
- Require proper authorization: Business Hours must belong to the business

- Request
  - Method: PUT
  - URL:
  - Headers:
    -Content-Type: application/json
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

- Error Response: Body validation errors
  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
    }
    ```

- Error Response: Couldn't find a Business with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
    }
    ```


<a name="Feature5"/>

## FEATURE 4: BUSINESS CATEGORIES

### Get all Business Categories by a Businesses id

Returns all the business categories that belong to a business specified by id.

- Require Authentication: false

- Request
  - Method: GET
  - URL:/api/businesses/:businessid/businesscategories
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

- Error response: Couldn't find a business with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
    }
    ```


### Create Business Categories for a Business based on the Businesses id

Create and return new business categories for a business specified by id.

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
  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
    }
    ```

- Error Response: Body validation errors
  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
    }
    ```

- Error Response: Couldn't find a business with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
    }
    ```


### Edit Business Categories for a Business based on the Businesses id

Update and return existing business categories.

- Require Authentication: false
- Require proper authorization: Business Categories must belong to the business

- Request
  - Method: PUT
  - URL:
  - Headers:
    -Content-Type: application/json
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

- Error Response: Body validation errors
  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
    }
    ```

- Error Response: Couldn't find a Business with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
    }
    ```

<a name="Feature6"/>

## FEATURE 6: IMAGES

### Delete an Image

Delete an existing image.

- Require Authentication: true
- Require proper authorization: Image must belong to the current user

- Request
  - Method: DELETE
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

- Error response: Couldn't find an image with specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
    }
    ```