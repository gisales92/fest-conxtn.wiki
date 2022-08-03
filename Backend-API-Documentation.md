# `FestConxtn` API Documentation

For a live demo of this api go to: PLACE LINK HERE

All routes are prefaced with `/api/`

## Errors

### Endpoint requires authentication

Endpoints that require the current user to be logged in.

- Request: endpoints that require authentication
- Error Response: Require authentication

  - Status Code: `401`
  - Headers:
    - Content-Type: `application/json`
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

  - Status Code: `403`
  - Headers:
    - Content-Type: `application/json`
  - Body:

    ```json
    {
      "message": "Forbidden",
      "statusCode": 403
    }
    ```

### All endpoints that utilize userId

All endpoints that use a :userId parameter in the URL of the request or in the request body.

- Error Response: User not found

  - Status Code: `404`
  - Headers:
    - Content-Type: `application/json`
  - Body:

    ```json
    {
      "message": "Unable to find a User with that ID",
      "statusCode": 404
    }
    ```

### All endpoints that utilize eventId

All endpoints that use an :eventId parameter in the URL of the request or in the request body.

- Error Response: Event not found

  - Status Code: `404`
  - Headers:
    - Content-Type: `application/json`
  - Body:

    ```json
    {
      "message": "Unable to find an Event with that ID",
      "statusCode": 404
    }
    ```

### All endpoints that utilize genreId

All endpoints that use a :genreId parameter in the URL of the request or in the request body.

- Error Response: Genre not found

  - Status Code: `404`
  - Headers:
    - Content-Type: `application/json`
  - Body:

    ```json
    {
      "message": "Unable to find a Genre with that ID",
      "statusCode": 404
    }
    ```

### All endpoints that utilize postId

All endpoints that use a :postId parameter in the URL of the request or in the request body.

- Error Response: Post not found

  - Status Code: `404`
  - Headers:
    - Content-Type: `application/json`
  - Body:

    ```json
    {
      "message": "Unable to find a Post with that ID",
      "statusCode": 404
    }
    ```

### All endpoints that utilize messageId

All endpoints that use a :messageId parameter in the request body.

- Error Response: Reply not found

  - Status Code: `404`
  - Headers:
    - Content-Type: `application/json`
  - Body:

    ```json
    {
      "message": "Unable to find a message with that ID",
      "statusCode": 404
    }
    ```

### All endpoints that utilize replyId

All endpoints that use a :replyId parameter in the URL of the requestor in the request body.

- Error Response: Reply not found

  - Status Code: `404`
  - Headers:
    - Content-Type: `application/json`
  - Body:

    ```json
    {
      "message": "Unable to find a Reply with that ID",
      "statusCode": 404
    }
    ```

### Validation errors

All post/put endpoints with information that is validated.

- Error Response: Validation Error

  - Status Code: `400`
  - Headers:
    - Content-Type: `application/json`
  - Body:

    ```json
    {
      "message": {
          "field": "Description of validation error"
      },
      "statusCode": 400
    }
    ```

## Session

### Get the Current User

Returns information about the current user that is logged in.

- Require Authentication: `true`
- Request

  - Method: `GET`
  - URL: `/auth/session`
  - Body: `none`

- Successful Response

  - Status Code: `200`
  - Headers:
    - Content-Type: `application/json`
  - Body:

    ```json
    {
      "id": 1,
      "firstName": "John",
      "lastName": "Doe",
      "email": "john.doe@aol.net",
      "username": "jswizzle",
      "profilePicUrl": "/images/j29a920ldnd0.png",
      "city": "Philadelphia",
      "state": "Pennsylvania"
    }
    ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

- Require Authentication: `false`
- Request

  - Method: `POST`
  - URL: `/auth/session`
  - Headers:
    - Content-Type: `application/json`
  - Body:

    ```json
    {
      "credential": "john.doe@aol.net",
      "password": "secret password"
    }
    ```

- Successful Response

  - Status Code: `200`
  - Headers:
    - Content-Type: `application/json`
  - Body:

    ```json
    {
      "id": 1,
      "firstName": "John",
      "lastName": "Doe",
      "email": "john.doe@aol.net",
      "username": "jswizzle",
      "profilePicUrl": "/images/j29a920ldnd0.png",
      "city": "Philadelphia",
      "state": "Pennsylvania"
      "token": ""
    }
    ```

- Error Response: Invalid credentials

  - Status Code: `401`
  - Headers:
    - Content-Type: `application/json`
  - Body:

    ```json
    {
      "message": "Invalid credentials",
      "statusCode": 401
    }
    ```

- Error response: Body validation errors

  - Status Code: `400`
  - Headers:
    - Content-Type: `application/json`
  - Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "credential": "Email or username is required",
        "password": "Password is required"
      }
    }
    ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

- Require Authentication: `false`
- Request

  - Method: `POST`
  - URL: `/auth/signup`
  - Headers:
    - Content-Type: `application/json`
  - Body:

    ```json
    {
      "firstName": "John",
      "lastLame": "Smith",
      "username": "jswizzle",
      "email": "john.smith@gmail.com",
      "password": "secret password"
    }
    ```

- Successful Response

  - Status Code: `200`
  - Headers:
    - Content-Type: `application/json`
  - Body:

    ```json
    {
      "id": 1,
      "firstName": "John",
      "lastLame": "Smith",
      "username": "jswizzle",
      "email": "john.smith@gmail.com",
      "token": ""
    }
    ```

- Error response: User already exists with the specified email or username

  - Status Code: `403`
  - Headers:
    - Content-Type: `application/json`
  - Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "email": "User with that email already exists",
        "username": "User with that username already exists"
      }
    }
    ```

- Error response: Body validation errors

  - Status Code: `400`
  - Headers:
    - Content-Type: `application/json`
  - Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "email": "Invalid email",
        "first_name": "First Name is required",
        "last_name": "Last Name is required"
      }
    }
    ```

### Logout a User

Log out a user

- Require Authentication: `false`
- Request

  - Method: `GET/POST`
  - URL: `/auth/logout`
  - Headers:
    - Content-Type: `application/json`
  - Body: `none`

- Successful Response

  - Status Code: `200`
  - Headers:
    - Content-Type: `application/json`
  - Body:

    ```json
    {
      "message": "User logged out"
    }
    ```

## Users

### Get Details of a User by Id

Returns the details of a user specified by its id.

- Require authentication: `false`
- Request

  - Method: `GET`
  - URL: `/users/:userId`
  - Body: `none`

- Successful Response

  - Status Code: `200`
  - Headers:
    - Content-Type: `application/json`
  - Body:

    ```json
    {
      "id": 1,
      "firstName": "John",
      "lastName": "Doe",
      "email": "john.doe@aol.net",
      "username": "jswizzle",
      "profilePicUrl": "/images/j29a920ldnd0.png",
      "city": "Philadelphia",
      "state": "Pennsylvania"
    }
    ```

- Errors Response: Couldn't find a User with the specified id

  - Status Code: `404`
  - Headers:
    - Content-Type: `application/json`
  - Body:

    ```json
    {
      "message": "Unable to find a User with that ID",
      "statusCode": 404
    }
    ```

## Events

### Get all Events

- Require authentication: `false`
- Request

  - Method: `GET`
  - URL: `/events`
  - Body: `none`

- Successful Response

  - Status Code: `200`
  - Headers:
    - Content-Type: `application/json`
  - Body:

  ```json
  {
    "events": [
      {
        "id": 1,
        "name": "Dirtybird Campout",
        "url": "dirtybird-campout",
        "genre": "House",
        "startDate": "2022-10-07",
        "endDate": "2022-10-09",
        "venueName": "Modesto Reservoir Campgrounds",
        "address": "123 Main Street",
        "city": "Modesto",
        "state": "California",
        "zipCode": "15237",
        "mainPicUrl": "/images/j29a920ldnd0.png",
        "description": "Welcome Campers to Dirtybird Campout - the most unique festival experience in the world. Your counselors are your favorite DJs. Your campmates - fellow fans from across the planet. And your itinerary - anything you can dream up!",
        "link": "https://dirtybirdcampout.com"
      }
    ]
  }
  ```

### Get Details of an Event from its id

Returns the details of an event specified by its id.

- Require Authentication: `false`
- Request

  - Method: `GET`
  - URL: `/events/:eventId`
  - Body: `none`

- Successful Response

  - Status Code: `200`
  - Headers:
    - Content-Type: `application/json`
  - Body:

    ```json
    {
      "id": 1,
      "name": "Dirtybird Campout",
      "url": "dirtybird-campout",
      "genre": "House",
      "startDate": "2022-10-07",
      "endDate": "2022-10-09",
      "venueName": "Modesto Reservoir Campgrounds",
      "address": "123 Main Street",
      "city": "Modesto",
      "state": "California",
      "zipCode": "15237",
      "mainPicUrl": "/images/j29a920ldnd0.png",
      "description": "Welcome Campers to Dirtybird Campout - the most unique festival experience in the world. Your counselors are your favorite DJs. Your campmates - fellow fans from across the planet. And your itinerary - anything you can dream up!",
      "link": "https://dirtybirdcampout.com",
      "images": [
        "/images/j29a920ldnd0.png",
        "/images/jjoaiw29.jpg",
        "/images/jsaowoo929.png"
      ]
    }
    ```

- Error response: Couldn't find an Event with the specified id

  - Status Code: `404`
  - Headers:
    - Content-Type: `application/json`
  - Body:

    ```json
    {
      "message": "Unable to find an Event with that ID",
      "status_code": 404
    }
    ```

### Get all Events by Genre Id

Get all Events who's Genre id matches the specified genreId.

- Require authentication: `false`
- Request

  - Method: `GET`
  - URL: `/events?genreId=1`
  - Body: None

- Successful Response

  - Status Code: `200`
  - Headers:
    - Content-Type: `application/json`
  - Body:

  ```json
  {
    "events": [
      {
        "id": 1,
        "name": "Dirtybird Campout",
        "url": "dirtybird-campout",
        "genre": "House",
        "startDate": "2022-10-07",
        "endDate": "2022-10-09",
        "venueName": "Modesto Reservoir Campgrounds",
        "address": "123 Main Street",
        "city": "Modesto",
        "state": "California",
        "zipCode": "15237",
        "mainPicUrl": "/images/j29a920ldnd0.png",
        "description": "Welcome Campers to Dirtybird Campout - the most unique festival experience in the world. Your counselors are your favorite DJs. Your campmates - fellow fans from across the planet. And your itinerary - anything you can dream up!",
        "link": "https://dirtybirdcampout.com"
      }
    ]
  }
  ```

## Genres

### Get all Event Genres

Returns all Genres and their ids.

- Require authentication: `false`
- Request

  - Method: `GET`
  - URL: `/genres`
  - Body: `none`

- Successful Response

  - Status Code: `200`
  - Headers:
    - Content-Type: `application/json`
  - Body:

  ```json
  {
    "genres": [
      {
        "id": 1,
        "type": "House"
      },
      {
        "id": 2,
        "type": "Bass"
      },
      {
        "id": 3,
        "type": "Techno"
      }
    ]
  }
  ```

### Get a User's subscribed genres

Get all genres subscribed to by the User with the specified userId.

- Require authentication: `false`
- Request

  - Method: `GET`
  - URL: `/users/:userId/genres`
  - Body: None

- Successful Response

  - Status Code: `200`
  - Headers:
    - Content-Type: `application/json`
  - Body:

  ```json
  {
    "genres": [
      {
        "id": 1,
        "type": "House"
      },
      {
        "id": 3,
        "type": "Techno"
      }
    ]
  }
  ```

### Get the current User's subscribed Genres

Get all genres subscribed to by the current User.

- Require authentication: `true`
- Request

  - Method: `GET`
  - URL: `/my/genres`
  - Body: None

- Successful Response

  - Status Code: `200`
  - Headers:
    - Content-Type: `application/json`
  - Body:

  ```json
  {
    "genres": [
      {
        "id": 1,
        "type": "House"
      },
      {
        "id": 3,
        "type": "Techno"
      }
    ]
  }
  ```

### Subscribe to a Genre

Subscribes the current User to a Genre.

- Require authentication: `true`
- Request

  - Method: `POST`
  - URL: `/my/genres`
  - Headers:
    - Content-Type: `application/json`
  - Body:

    ```json
    {
      "userId": 1,
      "genreId": 1
    }
    ```

- Successful Response

  - Status Code: `201`
  - Headers:
    - Content-Type: `application/json`
  - Body:

  ```json
  {
    "id": 1,
    "userId": 1,
    "genre": {
      "id": 1,
      "type": "House"
    }
  }
  ```

### Unsubscribe from a Genre

Unsubscribes the current User from a Genre specified by its id.

- Require authentication: `true`
- Request

  - Method: `DELETE`
  - URL: `/my/genres/:genreId`
  - Body: None

- Successful Response

  - Status Code: `200`
  - Headers:
    - Content-Type: `application/json`
  - Body:

    ```json
    {
      "message": "Successfully Unsubscribed",
      "statusCode": 200
    }
    ```

## RSVPs

### Get all RSVPs

Get a list of all the possible RSVP options

- Require Authentication: `false`
- Request

  - Method: `GET`
  - URL: `/rsvps`
  - Body: `none`

- Successful Response

  - Status Code: `200`
  - Headers:
    - Content-Type: `application/json`
  - Body:

    ```json
    {
      "rsvps": [
        {
          "id": 1,
          "type": "going"
        },
        {
          "id": 2,
          "type": "interested"
        }
      ]
    }
    ```

### Get a User's RSVP'd Events

Get all Events that have been RSVP'd to by the User with the specified userId.

- Require authentication: `false`
- Request

  - Method: `GET`
  - URL: `/users/:userId/events`
  - Body: None

- Successful Response

  - Status Code: `200`
  - Headers:
    - Content-Type: `application/json`
  - Body:

  ```json
  {
    "events": {
      "going": [
        {
          "id": 1,
          "name": "Dirtybird Campout",
          "url": "dirtybird-campout",
          "genre": "House",
          "startDate": "2022-10-07",
          "endDate": "2022-10-09",
          "venueName": "Modesto Reservoir Campgrounds",
          "address": "123 Main Street",
          "city": "Modesto",
          "state": "California",
          "zipCode": "15237",
          "mainPicUrl": "/images/j29a920ldnd0.png",
          "description": "Welcome Campers to Dirtybird Campout - the most unique festival experience in the world. Your counselors are your favorite DJs. Your campmates - fellow fans from across the planet. And your itinerary - anything you can dream up!",
          "link": "https://dirtybirdcampout.com"
        }
      ],
      "interested": [
        {
          "id": 1,
          "name": "Dirtybird Campout",
          "url": "dirtybird-campout",
          "genre": "House",
          "startDate": "2022-10-07",
          "endDate": "2022-10-09",
          "venueName": "Modesto Reservoir Campgrounds",
          "address": "123 Main Street",
          "city": "Modesto",
          "state": "California",
          "zipCode": "15237",
          "mainPicUrl": "/images/j29a920ldnd0.png",
          "description": "Welcome Campers to Dirtybird Campout - the most unique festival experience in the world. Your counselors are your favorite DJs. Your campmates - fellow fans from across the planet. And your itinerary - anything you can dream up!",
          "link": "https://dirtybirdcampout.com"
        }
      ]
    }
  }
  ```

### Get the current User's Events

Get all Events that have been RSVP'd to by the current User.

- Require authentication: `true`
- Request

  - Method: `GET`
  - URL: `/my/events`
  - Body: None

- Successful Response

  - Status Code: `200`
  - Headers:
    - Content-Type: `application/json`
  - Body:

  ```json
  {
    "events": {
      "going": [
        {
          "id": 1,
          "name": "Dirtybird Campout",
          "url": "dirtybird-campout",
          "genre": "House",
          "startDate": "2022-10-07",
          "endDate": "2022-10-09",
          "venueName": "Modesto Reservoir Campgrounds",
          "address": "123 Main Street",
          "city": "Modesto",
          "state": "California",
          "zipCode": "15237",
          "mainPicUrl": "/images/j29a920ldnd0.png",
          "description": "Welcome Campers to Dirtybird Campout - the most unique festival experience in the world. Your counselors are your favorite DJs. Your campmates - fellow fans from across the planet. And your itinerary - anything you can dream up!",
          "link": "https://dirtybirdcampout.com"
        }
      ],
      "interested": [
        {
          "id": 1,
          "name": "Dirtybird Campout",
          "url": "dirtybird-campout",
          "genre": "House",
          "startDate": "2022-10-07",
          "endDate": "2022-10-09",
          "venueName": "Modesto Reservoir Campgrounds",
          "address": "123 Main Street",
          "city": "Modesto",
          "state": "California",
          "zipCode": "15237",
          "mainPicUrl": "/images/j29a920ldnd0.png",
          "description": "Welcome Campers to Dirtybird Campout - the most unique festival experience in the world. Your counselors are your favorite DJs. Your campmates - fellow fans from across the planet. And your itinerary - anything you can dream up!",
          "link": "https://dirtybirdcampout.com"
        }
      ]
    }
  }
  ```

### RSVP to an Event

RSVP to an event

- Require authentication: `true`
- Request

  - Method: `POST`
  - URL: `/my/events`
  - Headers:
    - Content-Type: `application/json`
  - Body:

    ```json
    {
      "userId": 1,
      "eventId": 1,
      "rsvpId": 1
    }
    ```

- Successful Response

  - Status Code: `201`
  - Headers:
    - Content-Type: `application/json`
  - Body:

  ```json
  {
    "id": 1,
    "userId": 1,
    "event": {
      "id": 1,
      "name": "Dirtybird Campout",
      "url": "dirtybird-campout",
      "mainPicUrl": "/images/j29a920ldnd0.png"
    },
    "rsvp": "going"
  }
  ```

### Update RSVP to an Event

Change the current user's RSVP to an event

- Require authentication: `true`
- Request

  - Method: `PUT`
  - URL: `/my/events/:eventId`
  - Headers:
    - Content-Type: `application/json`
  - Body:

    ```json
    {
      "rsvpId": 2
    }
    ```

- Successful Response

  - Status Code: `200`
  - Headers:
    - Content-Type: `application/json`
  - Body:

  ```json
  {
    "id": 1,
    "userId": 1,
    "event": {
      "id": 1,
      "name": "Dirtybird Campout",
      "url": "dirtybird-campout",
      "mainPicUrl": "/images/j29a920ldnd0.png"
    },
    "rsvp": "interested"
  }
  ```

### Delete RSVP to an Event

Delete the current user's RSVP to an event

- Require authentication: `true`
- Request

  - Method: `DELETE`
  - URL: `/my/events/:eventId`
  - Body: None

- Successful Response

  - Status Code: `200`
  - Headers:
    - Content-Type: `application/json`
  - Body:

    ```json
    {
      "message": "Successfully deleted RSVP",
      "statusCode": 200
    }
    ```

## Posts

### Get an Event's Posts

Gets all the posts that have been created for an Event specified by eventId.

- Require authentication: `false`
- Request

  - Method: `GET`
  - URL: `/events/:eventId/posts`
  - Body: None

- Successful Response

  - Status Code: `200`
  - Headers:
    - Content-Type: `application/json`
  - Body:

  ```json
  {
    "posts": [
      {
        "id": 1,
        "user": {
          "id": 1,
          "username": "jswizzle",
          "profilePicUrl": "/images/j29a920ldnd0.png"
        },
        "event": {
          "id": 1,
          "name": "Dirtybird Campout",
          "url": "dirtybird-campout",
          "mainPicUrl": "/images/j29a920ldnd0.png"
        },
        "title": "Who's excited?",
        "body": "I'm looking forward to seeing everyone in a few months! Message me or reply if you want to meet up!",
        "time": "2022-07-25T14:48:00.000Z"
      }
    ]
  }
  ```

### Post to an Event

Make a Post to an Event specified by its eventId.

- Require authentication: `true`
- Request

  - Method: `POST`
  - URL: `/events/:eventId/posts`
  - Headers:
    - Content-Type: `application/json`
  - Body:

    ```json
    {
      "userId": 1,
      "eventId": 1,
      "title": "Who's excited?",
      "body": "I'm looking forward to seeing everyone in a few months! Message me or reply if you want to meet up!"
    }
    ```

- Successful Response

  - Status Code: `201`
  - Headers:
    - Content-Type: `application/json`
  - Body:

  ```json
  {
    "id": 1,
    "user": {
      "id": 1,
      "username": "jswizzle",
      "profilePicUrl": "/images/j29a920ldnd0.png"
    },
    "event": {
      "id": 1,
      "name": "Dirtybird Campout",
      "url": "dirtybird-campout",
      "mainPicUrl": "/images/j29a920ldnd0.png"
    },
    "title": "Who's excited?",
    "body": "I'm looking forward to seeing everyone in a few months! Message me or reply if you want to meet up!",
    "time": "2022-07-25T14:48:00.000Z"
  }
  ```

### Get a User's Posts

Gets all the Posts that have been created by a User specified by userId.

- Require authentication: `false`
- Request

  - Method: `GET`
  - URL: `/users/:userId/posts`
  - Body: None

- Successful Response

  - Status Code: `200`
  - Headers:
    - Content-Type: `application/json`
  - Body:

```json
{
  "posts": [
    {
      "id": 1,
      "user": {
        "id": 1,
        "username": "jswizzle",
        "profilePicUrl": "/images/j29a920ldnd0.png"
      },
      "event": {
        "id": 1,
        "name": "Dirtybird Campout",
        "url": "dirtybird-campout",
        "mainPicUrl": "/images/j29a920ldnd0.png"
      },
      "title": "Who's excited?",
      "body": "I'm looking forward to seeing everyone in a few months! Message me or reply if you want to meet up!",
      "time": "2022-07-25T14:48:00.000Z"
    }
  ]
}
```

### Get the current User's Posts

Gets all the Posts that have been created by the current User.

- Require authentication: `true`
- Request

  - Method: `GET`
  - URL: `/my/posts`
  - Body: None

- Successful Response

  - Status Code: `200`
  - Headers:
    - Content-Type: `application/json`
  - Body:

```json
{
  "posts": [
    {
      "id": 1,
      "user": {
        "id": 1,
        "username": "jswizzle",
        "profilePicUrl": "/images/j29a920ldnd0.png"
      },
      "event": {
        "id": 1,
        "name": "Dirtybird Campout",
        "url": "dirtybird-campout",
        "mainPicUrl": "/images/j29a920ldnd0.png"
      },
      "title": "Who's excited?",
      "body": "I'm looking forward to seeing everyone in a few months! Message me or reply if you want to meet up!",
      "time": "2022-07-25T14:48:00.000Z"
    }
  ]
}
```

### Edit a Post

Updates a Post made by the current User specified by its postId.

- Require authentication: `true`
- Request

  - Method: `PUT`
  - URL: `/my/posts/:postId`
  - Headers:
    - Content-Type: `application/json`
  - Body:

    ```json
    {
      "title": "Updated title",
      "body": "Updated post body"
    }
    ```

- Successful Response

  - Status Code: `200`
  - Headers:
    - Content-Type: `application/json`
  - Body:

  ```json
  {
    "id": 1,
    "user": {
      "id": 1,
      "username": "jswizzle",
      "profilePicUrl": "/images/j29a920ldnd0.png"
    },
    "event": {
      "id": 1,
      "name": "Dirtybird Campout",
      "url": "dirtybird-campout",
      "mainPicUrl": "/images/j29a920ldnd0.png"
    },
    "title": "Updated title",
    "body": "Updated post body",
    "time": "2022-07-25T14:48:00.000Z"
  }
  ```

### Delete a Post

Deletes a Post created by the current User specified by its postId.

- Require authentication: `true`
- Request

  - Method: `DELETE`
  - URL: `/my/posts/:postId`
  - Body: None

- Successful Response

  - Status Code: `200`
  - Headers:
    - Content-Type: `application/json`
  - Body:

    ```json
    {
      "message": "Successfully deleted post",
      "statusCode": 200
    }
    ```

## Replies

### Get a Post's Replies

Gets all the replies that have been created for a Post specified by postId.

- Require authentication: `false`
- Request

  - Method: `GET`
  - URL: `/posts/:postId/replies`
  - Body: None

- Successful Response

  - Status Code: `200`
  - Headers:
    - Content-Type: `application/json`
  - Body:

  ```json
  {
    "replies": [
      {
        "id": 1,
        "user": {
          "id": 1,
          "username": "jswizzle",
          "profilePicUrl": "/images/j29a920ldnd0.png"
        },
        "postId": 1,
        "body": "Yeah, me too!",
        "time": "2022-07-25T14:48:00.000Z"
      }
    ]
  }
  ```

### Reply to a Post

Reply to a Post specified by its postId.

- Require authentication: `true`
- Request

  - Method: `POST`
  - URL: `/posts/:postId/replies`
  - Headers:
    - Content-Type: `application/json`
  - Body:

    ```json
    {
      "userId": 1,
      "postId": 1,
      "body": "Yeah, me too!"
    }
    ```

- Successful Response

  - Status Code: `201`
  - Headers:
    - Content-Type: `application/json`
  - Body:

  ```json
  {
    "id": 1,
    "user": {
      "id": 1,
      "username": "jswizzle",
      "profilePicUrl": "/images/j29a920ldnd0.png"
    },
    "postId": 1,
    "body": "Yeah, me too!",
    "time": "2022-07-25T14:48:00.000Z"
  }
  ```

### Get a User's Replies

Gets all the replies that have been created by a User specified by userId.

- Require authentication: `false`
- Request

  - Method: `GET`
  - URL: `/users/:userId/replies`
  - Body: None

- Successful Response

  - Status Code: `200`
  - Headers:
    - Content-Type: `application/json`
  - Body:

```json
{
  "replies": [
    {
      "id": 1,
      "user": {
        "id": 1,
        "username": "jswizzle",
        "profilePicUrl": "/images/j29a920ldnd0.png"
      },
      "postId": 1,
      "body": "Yeah, me too!",
      "time": "2022-07-25T14:48:00.000Z"
    }
  ]
}
```

### Get the current User's Replies

Gets all the Replies that have been created by the current User.

- Require authentication: `true`
- Request

  - Method: `GET`
  - URL: `/my/replies`
  - Body: None

- Successful Response

  - Status Code: `200`
  - Headers:
    - Content-Type: `application/json`
  - Body:

```json
{
  "replies": [
    {
      "id": 1,
      "user": {
        "id": 1,
        "username": "jswizzle",
        "profilePicUrl": "/images/j29a920ldnd0.png"
      },
      "postId": 1,
      "body": "Yeah, me too!",
      "time": "2022-07-25T14:48:00.000Z"
    }
  ]
}
```

### Edit a Reply

Updates a Reply made by the current User specified by its replyId.

- Require authentication: `true`
- Request

  - Method: `PUT`
  - URL: `/my/replies/:replyId`
  - Headers:
    - Content-Type: `application/json`
  - Body:

    ```json
    {
      "body": "Updated reply body"
    }
    ```

- Successful Response

  - Status Code: `200`
  - Headers:
    - Content-Type: `application/json`
  - Body:

  ```json
  {
    "id": 1,
    "user": {
      "id": 1,
      "username": "jswizzle",
      "profilePicUrl": "/images/j29a920ldnd0.png"
    },
    "postId": 1,
    "body": "Updated reply body",
    "time": "2022-07-25T14:48:00.000Z"
  }
  ```

### Delete a Reply

Deletes a Reply created by the current User specified by its replyId.

- Require authentication: `true`
- Request

  - Method: `DELETE`
  - URL: `/my/replies/:replyId`
  - Body: None

- Successful Response

  - Status Code: `200`
  - Headers:
    - Content-Type: `application/json`
  - Body:

    ```json
    {
      "message": "Successfully deleted reply",
      "statusCode": 200
    }
    ```

## Messages

### Get the current User's Messages

Gets all the Messages that have been sent to or sent by the current User.

- Require authentication: `true`
- Request

  - Method: `GET`
  - URL: `/my/messages`
  - Body: None

- Successful Response

  - Status Code: `200`
  - Headers:
    - Content-Type: `application/json`
  - Body:

```json
{
  "messages": {
    "2": [
      {
        "id": 1,
        "sender": {
          "id": 1,
          "username": "jswizzle",
          "profilePicUrl": "/images/j29a920ldnd0.png"
        },
        "recipient": {
          "id": 2,
          "username": "kdawg",
          "profilePicUrl": "/images/h9a920lfsjfh.png"
        },
        "body": "Direct message body text",
        "time": "2022-07-26T14:48:00.000Z",
        "read": false
      }
    ]
  }
}
```

### Mark a current user's message as read, specified by messageId

Marks a Message that has been sent to the current User as read.

- Require authentication: `true`
- Request

  - Method: `GET`
  - URL: `/my/messages/:messageId`
  - Body: None

- Successful Response

  - Status Code: `200`
  - Headers:
    - Content-Type: `application/json`
  - Body:

```json
{
    "id": 1,
    "sender": {
        "id": 2,
        "username": "Strawhat_Luffy",
        "profilePicUrl": "image/upload/v1658975328/straw-hat-jolly-roger- joaks_t3w08o.jpg"
    },
    "recipient": {
        "id": 1,
        "username": "Demo-lition",
        "profilePicUrl": "/image/upload/v1658976281/concert-3084876_960_720_alhnbw.jpg"
    },
    "body": "Hey! Do you want to join my crew?",
    "time": "2022-08-01T19:33:01.328Z",
    "read": true
}
```

### Send a Message

Sends a Message.

- Require authentication: `true`
- Request

  - Method: `POST`
  - URL: `/my/messages`
  - Headers:
    - Content-Type: `application/json`
  - Body:

    ```json
    {
      "senderId": 1,
      "recipientId": 2,
      "body": "Direct message body text"
    }
    ```

- Successful Response

  - Status Code: `201`
  - Headers:
    - Content-Type: `application/json`
  - Body:

  ```json
  {
    "id": 1,
    "sender": {
      "id": 1,
      "username": "jswizzle",
      "profilePicUrl": "/images/j29a920ldnd0.png"
    },
    "recipient": {
      "id": 2,
      "username": "kdawg",
      "profilePicUrl": "/images/h9a920lfsjfh.png"
    },
    "body": "Direct message body text",
    "time": "2022-07-26T14:48:00.000Z",
    "read": false
  }
  ```
