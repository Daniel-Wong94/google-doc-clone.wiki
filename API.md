# `DocuSync (Google Docs clone) Project`

## Database Schema Design

![image](https://user-images.githubusercontent.com/90014250/217633060-4f5e8e22-e18d-4706-a62a-1d0c9d9a8a52.png)


## API Documentation

## USER AUTHENTICATION/AUTHORIZATION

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
      "message": "Authentication required"
    }
    ```

### All endpoints that require proper authorization

All endpoints that require the current user to have the
correct role(s) or permission(s).

- Request: endpoints that require proper authorization
- Error Response: Require proper authorization

  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Forbidden"
    }
    ```

### Get the Current User

Returns the information about the current user that is logged in.

- Require Authentication: true
- Request

  - Method: GET
  - URL: /api/auth
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "full_name": "Demo User",
      "email": "demo_user@email.com",
    }
    ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

- Require Authentication: false
- Request

  - Method: POST
  - URL: /api/auth/login
  - Headers:
    - Content-Type: application/json
  - Body:
    - Credential can be email or username

    ```json
    {
      "credential": "demo_user@email.com",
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
      "full_name": "Demo User",
      "email": "demo_user@email.com",
    }
    ```

- Error Response: Invalid credentials

  - Status Code: 401
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Invalid credentials",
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
      "statusCode": 400,
      "errors": {
        "credential": "Username or Email is required",
        "password": "Password is required"
      }
    }
    ```

### Log Out a User

Logs out a current user and returns successful message.

- Require Authentication: true
- Request

  - Method: DELETE
  - URL: /api/session/logout
  - Headers:
    - Content-Type: application/json
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body

    ```json
    {
      "message": "Successfully logged out"
    }
    ```

- Error Response

  - No current user logged in
  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "No user currently logged in"
    }
    ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

- Require Authentication: false
- Request

  - Method: POST
  - URL: /api/users/signup
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "full_name": "Demo User",
      "email": "demo_user@email.com",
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
      "full_name": "Demo User",
      "email": "demo_user@email.com"
    }
    ```

- Error response: User already exists with the specified email or username

  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "User already exists",
      "errors": {
        "email": "User with that email already exists",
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
        "fullName": "Name is required",
        "password": "Password has to be between 6 - 15 characters with no special characters"
      }
    }
    ```

## Documents

### Get all Documents

Returns all documents.

- Require Authentication: true
- Request

  - Method: GET
  - URL: /api/documents
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "Documents": [
        {
          "id": 1,
          "name": "Document Name",
          "text": "long HTML string",
          "thumbnail": "image URL",
          "last_edited": "date",
          "created_at": "date",
          "owner_id": 1
        }
      ]
    }
    ```

### Get Document Detail

Return the details of a Document by Id.

- Require Authentication: true
- Request

  - Method: GET
  - URL: /api/documents/:documentId
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "Documents": {
          "id": 1,
          "name": "Document Name",
          "text": "long HTML string",
          "thumbnail": "image URL",
          "last_edited": "date",
          "created_at": "date",
          "owner": {
              "id": 1,
              "full_name": "demo user",
              "email": "test@email.com",
              "color": "#FFFFFF"
           },
          "users": [<User>],
          "comments": [<Comments>],
          "messages": [<Messages>]
        }
    }
    ```

### Create a Document

Create and return a new document.

- Require Authentication: true
- Request

  - Method: POST
  - URL: /api/documents
  - Body: 

    ```json
    {
      "name" : "document name",
      "thumbnail" : "image URL",
      "text": "document text"
    }
    ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "Documents": [
        {
          "id": 1,
          "name": "Document Name",
          "text": "long HTML string",
          "thumbnail": "image URL",
          "last_edited": "date",
          "created_at": "date",
          "owner_id": 1
        }
      ]
    }
    ```