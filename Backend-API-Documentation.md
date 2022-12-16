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

<a name="Feature1"/>
<a name="Feature2"/>
<a name="Feature3"/>
<a name="Feature4"/>
<a name="Feature5"/>
<a name="Feature6"/>