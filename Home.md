# Crib Rave
Cribbage forum/multiplayer cribbage site

## USER AUTHENTICATION/AUTHORIZATION
### All endpoints that require authentication

All endpoints that require a current user to be logged in.

* Request: endpoints that require authentication
* Error Response: Require authentication
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Authentication required"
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
      "message": "Forbidden"
    }
    ```

### Get the Current User

Returns the information about the current user that is logged in.

* Require Authentication: false
* Request

  * Method: GET
  * URL: /api/session

  * Body: none

* Successful Response when there is a logged in user
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
        "username": "JohnSmith"
        "profilePicture": "https://demo.com"
      }
    }
    ```

* Successful Response when there is no logged in user
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": null
    }
    ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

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
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
        "profilePicture": "https://demo.com"
        "username": "JohnSmith"
      }
    }
    ```

* Error Response: Invalid credentials
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Invalid credentials"
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "credential": "Email or username is required",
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
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "profilePicture": "https://demo.com"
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
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
        "username": "JohnSmith"
        "profilePicture": "https://demo.com"
      }
    }
    ```

* Error response: User already exists with the specified email
  * Status Code: 500
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "errors": {
        "email": "User with that email already exists"
      }
    }
    ```

* Error response: User already exists with the specified username
  * Status Code: 500
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "errors": {
        "username": "User with that username already exists"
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
      "message": "Bad Request",
      "errors": {
        "email": "Invalid email",
        "username": "Username is required",
        "firstName": "First Name is required",
        "lastName": "Last Name is required"
      }
    }
    ```
## POSTS

### Get all posts
* Require Authentication: false
* Request

  * Method: GET
  * URL: /api/posts

  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Posts": [
        {
          "id": 1,
          "userId": 1,
          "title": "Cribbage is cool",
          "description": "Don't you love cribbage?",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
        },
        {
          "id": 2,
          "userId": 2,
          "title": "Cribbage is terrible",
          "description": "Don't you hate cribbage?",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
        }
      ]
    }
    ```
### Get all current User Posts

Returns all posts that a user has made

* Require Authentication: true
* Request

  * Method: GET
  * URL: /api/posts/current

  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "Posts": [
        {
          "id": 1,
          "userId": 1,
          "title": "Cribbage is cool",
          "description": "Don't you love cribbage?",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
        },
        {
          "id": 2,
          "userId": 1,
          "title": "Cribbage is amazing",
          "description": "Don't you adore cribbage?",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
        }
      ]
    }
    ```

### Get details of a post from an id

Returns the details of a post by its id.

* Require Authentication: false
* Request

  * Method: GET
  * URL: /api/posts/:postId

  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body: 
    ```json
    {
      "id": 1,
      "userId": 1,
      "title": "Cribbage is cool",
      "description": "Don't you love cribbage?",
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36",
      "Images": [ 
        {
          "id": 1,
          "postId": 1,
          "url": "https://demo.com"
        },
        {
          "id": 2,
          "postId": 1,
          "url": "https://demo2.com"
        }
      ]
    }
    ```

* Error response: Couldn't find a post with the specified id
  * Status Code: 404
  * Headers:
      * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Spot couldn't be found"
    }
    ```
### Create a Post

Creates and returns a new post.

* Require Authentication: true
* Request

  * Method: POST
  * URL: /api/posts/new

  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "userId": 1,
      "title": "Cribbage is cool",
      "description": "Don't you love cribbage?"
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
      "title": "Cribbage is cool",
      "description": "Don't you love cribbage?",
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36"
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "title": "Name must be included",
        "description": "Description must be included",
      }
    }
    ```

### Add an Image to a Post through postId

Create and return a new image for a spot specified by id.

* Require Authentication: true
* Require proper authorization: Post must belong to the current user
* Request

  * Method: POST
  * URL: /api/posts/:postId/images

  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "url": "https://demo.com"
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
      "url": "image url"
    }
    ```

* Error response: Couldn't find a Post with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Post does not exist"
    }
    ```

### Edit a Post

Updates and returns an existing spot.

* Require Authentication: true
* Require proper authorization: Post must belong to the current user
* Request

  * Method: PUT
  * URL: /api/posts/:postId

  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "title": "Cribbage rules!",
      "description": "Let's play some cribbage!",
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
      "userId": 1,
      "title": "Cribbage rules!",
      "description": "Let's play some cribbage!",
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-20 10:06:40"
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "title": "Must include a title",
        "description": "Must include a body of at least 10 characters"
      }
    }
    ```

* Error response: Couldn't find a Post with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Post doesn't exist"
    }
    ```

### Delete a Post

Deletes an existing post.

* Require Authentication: true
* Require proper authorization: Post must belong to the current user
* Request

  * Method: DELETE
  * URL: /api/posts/:postId

  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted"
    }
    ```

* Error response: Couldn't find a Post with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Post couldn't be found"
    }
    ```

## COMMENTS

### Get all Comments of the current User

Returns all the reviews written by the current user.

* Require Authentication: true
* Request

  * Method: GET
  * URL: /api/comments/current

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
          "postId": 1,
          "commentText": "I totally agree!",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36" ,
          "User": {
            "id": 1,
            "username": "JohnSmith"
          },
          "Post": {
            "id": 2,
            "userId": 2,
            "title": "I hate cribbage",
            "description": "Who else hates cribbage?"
          },
        }
      ]
    }
    ```

* Error response: No logged in user
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "No user is logged in"
    }
    ```

### Get all Comments by a postId

Returns all the Comments that belong to a Post through a specified id.

* Require Authentication: false
* Request

  * Method: GET
  * URL: /api/posts/:postId/comments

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
          "postId": 1,
          "commentText": "I totally agree!",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36" ,
          "User": {
            "id": 1,
            "username": "JohnSmith"
          }
        },
        {
          "id": 1,
          "userId": 2,
          "postId": 1,
          "commentText": "I totally disagree!!",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36" ,
          "User": {
            "id": 2,
            "username": "crib-hater"
          }
        }
      ]
    }
    ```

* Error response: Couldn't find a Post with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Post doesn't exist"
    }
    ```

### Create a Comment for a Post based on the Post's id

Create and return a new comment for a post specified by id.

* Require Authentication: true
* Request

  * Method: POST
  * URL: /api/posts/:postId/comments/new

  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "commentText": "This was an awesome spot!"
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
      "postId": 1,
      "commentText": "I totally agree!",
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36"
    }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "commentText": "Must include a comment"
      }
    }
    ```

* Error response: Couldn't find a Post with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Post doesn't exist"
    }
    ```

### Edit a Comment

Update and return an existing comment.

* Require Authentication: true
* Require proper authorization: Comment must belong to the current user
* Request

  * Method: PUT
  * URL: /api/comments/:commentId

  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "commentText": "This was an awesome spot!"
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
      "userId": 1,
      "postId": 1,
      "commentText": "I couldn't agree more!",
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-20 10:06:40"
    }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "commentText": "Review text is required"
      }
    }
    ```

* Error response: Couldn't find a Comment with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Comment doesn't exist"
    }
    ```
### Delete a Comment

Delete an existing comment.

* Require Authentication: true
* Require proper authorization: Review must belong to the current user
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
      "message": "Successfully deleted"
    }
    ```

* Error response: Couldn't find a Comment with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Comment doesn't exist"
    }
    ```

### Add an Upvote to a Post based on the Post's id

Add an upvote to a specified Post

* Require Authentication: true
* Request

  * Method: POST
  * URL: /api/:postId/upvote

  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "isUpvote": true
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
      "userId": 1,
      "postId": 1
      "isUpvote": true,
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36"
    }
    ```

* Error response: Couldn't find a Post with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Post doesn't exist"
    }
    ```

### Remove upvote

Delete an existing upvote.

* Require Authentication: true
* Require proper authorization: Upvote must belong to the current user
* Request

  * Method: DELETE
  * URL: /api/:postId/upvote

  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully removed"
    }
    ```

* Error response: Couldn't find the specified Post
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Post doesn't exist"
    }
    ```
