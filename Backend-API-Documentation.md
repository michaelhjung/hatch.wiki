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


#


## User
### Get the Current User
Returns the information about the current user that is logged in.

- Require Authentication: True
- Request
  - Method: GET
  - URL: /api/auth/
  - Body: None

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
      "username": "johnsmith",
      "email": "john.smith@gmail.com",
      "profile_pic": "profile_pic.url",
      "secret_code": "pancakes1",
      "viz": 3,
      "won": false,
      "current_room": 1,
      "Event_Logs": [
        {
            "id": 1,
            "room_id": 1,
            "user_id": 1,
            "title": "Waking Up",
            "body": "You wake up with a bad headache. Your vision is blurry.",
            "created_at": "2022-10-23 17:13:34",
            "updated_at": "2022-10-23 17:13:34"
        }
      ],
      "Items": [
        {
            "id": 1,
            "room_id": 1,
            "user_id": 1,
            "name": "key",
            "serial_id": "K5723EFG",
            "created_at": "2022-10-23 17:17:20",
            "updated_at": "2022-10-23 17:17:20"
        }
      ],
      "Notes": [
        {
            "id": 1,
            "user_id": 1,
            "title": "Room 1",
            "body": "My secret code is: bananapancakes1",
            "created_at": "2022-10-23 17:15:07",
            "updated_at": "2022-10-23 17:15:07"
        }
      ],
      "Rooms": [
        {
          "id": 1,
          "user_id": 1,
          "progress_id": 1,
          "name": "Start",
          "entered": false,
          "created_at": "2022-10-23 17:11:07",
          "updated_at": "2022-10-23 17:11:07"
        }
      ]
    }
    ```


### Log in a User
Logs in a current User with valid credentials and returns the current User's information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/auth/
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "email": "john.smith@gmail.com",
      "password": "secret password"
    }
    ```
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  - Body:
    ```json
    {
      "id": 1,
      "first_name": "John",
      "last_name": "Smith",
      "username": "johnsmith",
      "email": "john.smith@gmail.com",
      "profile_pic": "profile_pic.url",
      "secret_code": "pancakes1",
      "viz": 3,
      "won": false,
      "current_room": 1,
      "Event_Logs": [
        {
            "id": 1,
            "room_id": 1,
            "user_id": 1,
            "title": "Waking Up",
            "body": "You wake up with a bad headache. Your vision is blurry.",
            "created_at": "2022-10-23 17:13:34",
            "updated_at": "2022-10-23 17:13:34"
        }
      ],
      "Items": [
        {
            "id": 1,
            "room_id": 1,
            "user_id": 1,
            "name": "key",
            "serial_id": "K5723EFG",
            "created_at": "2022-10-23 17:17:20",
            "updated_at": "2022-10-23 17:17:20",
        }
      ],
      "Notes": [
        {
            "id": 1,
            "user_id": 1,
            "title": "Room 1",
            "body": "My secret code is: bananapancakes1",
            "created_at": "2022-10-23 17:15:07",
            "updated_at": "2022-10-23 17:15:07"
        }
      ],
      "Rooms": [
        {
          "id": 1,
          "user_id": 1,
          "progress_id": 1,
          "name": "Start",
          "entered": false,
          "created_at": "2022-10-23 17:11:07",
          "updated_at": "2022-10-23 17:11:07"
        }
      ]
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
        "credential": "Email or username is required",
        "password": "Password is required"
      }
    }
    ```


### Sign Up a User
Creates a new user, logs them in as the current User, and returns the current
User's information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/users/
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "first_name": "John",
      "last_name": "Smith",
      "username": "johnsmith",
      "email": "john.smith@gmail.com",
      "profile_pic": "profile_pic.url",
      "secret_code": "pancakes1"
    }
    ```
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  - Body:
    ```json
    {
      "id": 1,
      "first_name": "John",
      "last_name": "Smith",
      "username": "johnsmith",
      "email": "john.smith@gmail.com",
      "profile_pic": "profile_pic.url",
      "secret_code": "pancakes1",
      "viz": 1,
      "won": false,
      "current_room": 1,
      "created_at": "2022-10-23 17:11:07",
      "updated_at": "2022-10-23 17:15:07",
      "Event_Logs": [],
      "Items": [],
      "Notes": [],
      "Rooms": []
    }
    ```
* Error response: User already exists with the specified email
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "errors": [
        "email : Email address is already in use."
      ]
    }
    ```
* Error response: User already exists with the specified username
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "errors": [
        "username : Username is already in use."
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
      "message": "Validation error",
      "status_code": 400,
      "errors": {
        "email": "Invalid email",
        "first_name": "First name is required",
        "last_name": "Last name is required",
        "username": "Username is required",
        "secret_code": "Secret code is required",
      }
    }
    ```

### Update a User
Updates and returns an existing User.

- Require Authentication: True
- Require Proper Authorization: User account must belong to the current logged in user.
- Request
  - Method: PUT
  * URL: /api/users/<int:user_id>
  - Headers:
    - Content-Type: application/json
  * Body:
    ```json
    {
      "viz": 2,
      "won": true,
      "current_room": 6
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
      "username": "johnsmith",
      "email": "john.smith@gmail.com",
      "profile_pic": "profile_pic.url",
      "secret_code": "pancakes1",
      "viz": 2,
      "won": true,
      "current_room": 7,
      "created_at": "2022-10-23 17:11:07"
      "updated_at": "2022-10-31 13:57:01"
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
        "viz": "Viz must be an integer between 1-3",
        "won": "Won must be a boolean",
        "current_room": "Current room must be an integer between 1-8",
      }
    }
    ```


#


## Room
### Get all Rooms owned by the current User
Returns all of the current user's Rooms.

- Require Authentication: True
- Request
  - Method: GET
  - URL: /api/rooms/
  - Body: None
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "Rooms": [
        {
          "id": 1,
          "user_id": 1,
          "progress_id": 1,
          "name": "Start",
          "entered": false,
          "Images": [
            {
              "id": 1,
              "room_id": 1,
              "name": "The Cave",
              "image": "cave-img.url",
              "order": 1
            }
          ],
          "Event_Logs": [
            {
                "id": 1,
                "room_id": 1,
                "user_id": 1,
                "title": "Waking Up",
                "body": "You wake up with a bad headache. Your vision is blurry.",
                "created_at": "2022-10-23 17:13:34",
                "updated_at": "2022-10-23 17:13:34"
            }
          ],
          "Items": [
            {
                "id": 1,
                "room_id": 1,
                "user_id": 1,
                "name": "key",
                "serial_id": "K5723EFG",
                "created_at": "2022-10-23 17:17:20",
                "updated_at": "2022-10-23 17:17:20"
            }
          ],
        }
      ]
    }
    ```


### Get Details of a user's Room by id
Returns the details of a Room specified by its id.

- Require Authentication: True
- Request
  - Method: GET
  - URL: /api/rooms/<int:room_id>
  - Body: None
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
  ```json
  {
    "id": 1,
    "user_id": 1,
    "progress_id": 1,
    "name": "Start",
    "entered": false,
    "Images": [
      {
        "id": 1,
        "room_id": 1,
        "name": "The Cave",
        "image": "cave-img.url",
        "order": 1
      }
    ],
    "Event_Logs": [
      {
        "id": 1,
        "room_id": 1,
        "user_id": 1,
        "title": "Waking Up",
        "body": "You wake up with a bad headache. Your vision is blurry.",
        "created_at": "2022-10-23 17:13:34",
        "updated_at": "2022-10-23 17:13:34"
      }
    ],
    "Items": [
      {
        "id": 1,
        "room_id": 1,
        "user_id": 1,
        "name": "key",
        "serial_id": "K5723EFG",
        "created_at": "2022-10-23 17:17:20",
        "updated_at": "2022-10-23 17:17:20"
      }
    ],
  }
  ```
- Error Response: Couldn't find Room with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Room couldn't be found.",
      "status_code": 404
    }
    ```


### Create a Room
Creates and returns a new Room.

- Require Authentication: True
- Request:
  - Method: POST
  - URL: /api/rooms/
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "progress_id": 1,
      "name": "Start",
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
      "progress_id": 1,
      "name": "Start",
      "entered": false,
      "created_at": "2022-10-23 17:11:07",
      "updated_at": "2022-10-23 17:11:07"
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
         "progress_id": "Progress ID is required.",
         "name": "Name of room is required."
       }
    }
    ```


### Update a Room
Updates and returns an existing Room.

- Require Authentication: True
- Require Proper Authorization: Room must belong to the current logged in user.
- Request
  - Method: PUT
  - URL: /api/rooms/<int:room_id>
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "progress_id": 1,
      "name": "Start (edited)",
      "entered": true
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
      "progress_id": 1,
      "name": "Start (edited)",
      "entered": true,
      "created_at": "2022-10-23 17:11:07",
      "updated_at": "2022-10-24 12:02:57"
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
         "progress_id": "Progress ID is required.",
         "name": "Name of room is required.",
         "entered": "Entered boolean is required."
       }
    }
    ```
- Error Response: Couldn't find a Room with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Room couldn't be found",
      "statusCode": 404
    }
    ```


### Delete a Room
Deletes an existing Room.

- Require Authentication: True
- Require Proper Authorization: Room must belong to the current logged in user.
- Request
  - Method: DELETE
  - URL: /api/rooms/<int:room_id>
  - Body: None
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
- Error Response: Couldn't find a Room with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Room couldn't be found",
      "statusCode": 404
    }
    ```


#


## RoomImage
### Get all Room Images by Room id
Returns all of a room's images

- Require Authentication: True
- Request
  - Method: GET
  - URL: /api/rooms/<int:room_id>/images
  - Body: None
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "Images": [
        {
          "id": 1,
          "room_id": 1,
          "name": "The Cave",
          "img": "cave-img.url",
          "order": 1
        }
      ]
    }
    ```
- Error Response: Couldn't find Room Images with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Room couldn't be found.",
      "status_code": 404
    }
    ```


### Get Details of a Room Image by Room Image id
Returns the details of a Room Image specified by a Room id.

- Require Authentication: True
- Request
  - Method: GET
  - URL: /api/images/<int:room_img_id>
  - Body: None
-Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
  ```json
  {
    "id": 1,
    "room_id": 1,
    "name": "The Cave",
    "image": "cave-img.url",
    "order": 1
  }
- Error Response: Couldn't find Room Image with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Room Image couldn't be found.",
      "status_code": 404
    }
    ```


### Create a Room Image
Creates and returns a new Room Image.

- Require Authentication: True
- Request:
  - Method: POST
  - URL: /api/images/
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "room_id": 1,
      "name": "The Cave",
      "img": "cave-img.url",
      "order": 1
    }
- Successful Response
  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "id": 1,
      "room_id": 1,
      "name": "The Cave",
      "img": "cave-img.url",
      "order": 1
      "created_at": "2022-10-23 17:11:07",
      "updated_at": "2022-10-23 17:11:07"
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
         "room_id": "Room ID is required.",
         "name": "Name of room is required.",
         "img": "Room image url is required.",
         "order": "Order of room image is required."
       }
    }
    ```


### Delete a Room Image
Deletes an existing Room Image.

- Require Authentication: True
- Require Proper Authorization: Room of room image must belong to the current logged in user.
- Request
  - Method: DELETE
  - URL: /api/images/<int:room_id>
  - Body: None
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
- Error Response: Couldn't find a Room Image with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Room Image couldn't be found",
      "statusCode": 404
    }
    ```


#


## Item
### Get all items owned by the current User
Returns all of the current user's Items.

- Require Authentication: True
- Request
  - Method: GET
  - URL: /api/items/
  - Body: None
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "Items": [
        {
          "id": 1,
          "room_id": 1,
          "user_id": 1,
          "name": "key",
          "serial_id": "K5723EFG",
          "created_at": "2022-10-23 17:17:20",
          "updated_at": "2022-10-23 17:17:20"
        }
      ],
    }
    ```


### Get Details of an Item by ID
Returns the details of an Item specified by its id.

- Require Authentication: True
- Request
  - Method: GET
  - URL: /api/items/<int:item_id>
  - Body: None
-Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
  ```json
  {
    "id": 1,
    "room_id": 1,
    "user_id": null,
    "name": "key",
    "serial_id": "K5723EFG",
    "created_at": "2022-10-23 17:17:20",
    "updated_at": "2022-10-23 17:17:20"
  }
  ```
- Error Response: Couldn't find the Item with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Item couldn't be found.",
      "status_code": 404
    }
    ```


### Create an Item
Creates and returns a new Item.

- Require Authentication: True
- Request:
  - Method: POST
  - URL: /api/items/
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "name": "bat",
      "serial_id": "Q4302G",
      "img": "bat_img.url"
    }
    ```
- Successful Response
  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "id": 2,
      "room_id": 1,
      "user_id": 1,
      "name": "bat",
      "serial_id": "Q4302G",
      "img": "bat_img.url",
      "created_at": "2022-10-25 20:01:49",
      "updated_at": "2022-10-25 20:01:49"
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
         "name": "Name of item is required.",
         "serial_id": "Serial ID is required.",
         "img": "Image is required.",
       }
    }
    ```


### Update an Item
Updates and returns an existing Item.

- Require Authentication: True
- Require Proper Authorization: Item must belong to the current logged in user.
- Request
  - Method: PUT
  - URL: /api/items/<int:item_id>
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "name": "water",
      "serial_id": "W4T3R",
      "img": "water_img.url"
    }
    ```
- Successful Response
  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "id": 2,
      "room_id": 1,
      "user_id": 1,
      "name": "water",
      "serial_id": "W4T3R",
      "img": "water_img.url",
      "created_at": "2022-10-25 20:01:49",
      "updated_at": "2022-10-26 21:05:30"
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
         "name": "Name of item is required.",
         "serial_id": "Serial ID is required.",
         "img": "Image is required.",
       }
    }
    ```
- Error Response: Couldn't find an Item with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Item couldn't be found",
      "statusCode": 404
    }
    ```


### Delete an Item
Deletes an existing Item.

- Require Authentication: True
- Require Proper Authorization: Item must belong to the current logged in user.
- Request
  - Method: DELETE
  - URL: /api/items/<int:item_id>
  - Body: None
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
- Error Response: Couldn't find an Item with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Item couldn't be found",
      "statusCode": 404
    }
    ```


#


## EventLog
### Get all EventLogs owned by the current User
Returns all of the current user's Event Logs.

- Require Authentication: True
- Request
  - Method: GET
  - URL: /api/logs/user
  - Body: None
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "Event_Logs": [
        {
          "id": 1,
          "room_id": 1,
          "user_id": 1,
          "title": "Waking Up",
          "body": "You wake up with a bad headache. Your vision is blurry.",
          "created_at": "2022-10-23 17:13:34",
          "updated_at": "2022-10-23 17:13:34"
        }
      ],
    }
    ```


### Get all EventLogs owned by a Room
Returns all of a Room's Event Logs.

- Require Authentication: True
- Request
  - Method: GET
  - URL: /api/logs/room/<int:room_id>
  - Body: None
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "Event_Logs": [
        {
          "id": 1,
          "room_id": 1,
          "user_id": 1,
          "title": "Waking Up",
          "body": "You wake up with a bad headache. Your vision is blurry.",
          "created_at": "2022-10-23 17:13:34",
          "updated_at": "2022-10-23 17:13:34"
        }
      ],
    }
    ```


### Get Details of an Event Log by ID
Returns the details of an Event Log specified by its id.

- Require Authentication: True
- Request
  - Method: GET
  - URL: /api/logs/<int:log_id>
  - Body: None
-Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
  ```json
    {
      "id": 1,
      "room_id": 1,
      "user_id": 1,
      "title": "Waking Up",
      "body": "You wake up with a bad headache. Your vision is blurry.",
      "created_at": "2022-10-23 17:13:34",
      "updated_at": "2022-10-23 17:13:34"
    }
  ```
- Error Response: Couldn't find the Event Log with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Event log couldn't be found.",
      "status_code": 404
    }
    ```


### Create an Event Log
Creates and returns a new Event Log.

- Require Authentication: True
- Request:
  - Method: POST
  - URL: /api/logs/
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "room_id": 1,
      "user_id": null,
      "title": "Waking Up",
      "body": "You wake up with a bad headache. Your vision is blurry.",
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
      "room_id": 1,
      "user_id": 1, 
      "title": "Waking Up",
      "body": "You wake up with a bad headache. Your vision is blurry.",
      "created_at": "2022-10-23 17:13:34",
      "updated_at": "2022-10-23 17:13:34"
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
        "room_id": "Room ID is required",
        "title": "Title is required",
        "body": "Event log body is required",
      }
    }
    ```


### Update an Event Log
Updates and returns an existing Event Log.

- Require Authentication: True
- Require Proper Authorization: Event Log must belong to the current logged in user.
- Request
  - Method: PUT
  - URL: /api/logs/<int:log_id>
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "title": "Going to Sleep",
      "body": "You are tired. So you go to sleep",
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
      "room_id": 1,
      "user_id": 1,
      "title": "Going to Sleep",
      "body": "You are tired. So you go to sleep",
      "created_at": "2022-10-23 17:13:34",
      "updated_at": "2022-10-29 08:00:02"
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
        "title": "Title is required",
        "body": "Event log body is required",
      }
    }
    ```
- Error Response: Couldn't find an Event Log with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Event log couldn't be found",
      "statusCode": 404
    }
    ```


### Delete an Event Log
Deletes an existing Event Log.

- Require Authentication: True
- Require Proper Authorization: Event Log must belong to the current logged in user.
- Request
  - Method: DELETE
  - URL: /api/logs/<int:log_id>
  - Body: None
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
- Error Response: Couldn't find an Event Log with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Event log couldn't be found",
      "statusCode": 404
    }
    ```


#


## Note
### Get all Notes owned by the current User
Returns all of the current user's Notes.

- Require Authentication: True
- Request
  - Method: GET
  - URL: /api/notes/
  - Body: None
- Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "Notes": [
        {
          "id": 1,
          "user_id": 1,
          "title": "My Note",
          "body": "Note to self: my secret_code is bananapancakes1.",
          "created_at": "2022-10-23 17:15:07",
          "updated_at": "2022-10-23 17:15:07"
        }
      ],
    }
    ```


### Get Details of a Note by ID
Returns the details of a note specified by its id.

- Require Authentication: <b>False</b>
- Request
  - Method: GET
  - URL: /api/notes/<int:note_id>
  - Body: None
-Successful Response
  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:
  ```json
    {
      "id": 1,
      "user_id": 1,
      "title": "My Note",
      "body": "Note to self: my secret_code is bananapancakes1.",
      "created_at": "2022-10-23 17:15:07",
      "updated_at": "2022-10-23 17:15:07"
    }
  ```
- Error Response: Couldn't find the Note with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Note couldn't be found.",
      "status_code": 404
    }
    ```


### Create a Note
Creates and returns a new Note.

- Require Authentication: True
- Request:
  - Method: POST
  - URL: /api/notes/
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "title": "My Note",
      "body": "Note to self: my secret_code is bananapancakes1."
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
        "title": "My Note",
        "body": "Note to self: my secret_code is bananapancakes1.",
        "created_at": "2022-10-23 17:15:07",
        "updated_at": "2022-10-23 17:15:07"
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
        "title": "Title is required",
        "body": "Note body is required",
      }
    }
    ```


### Update a Note
Updates and returns an existing Note.

- Require Authentication: True
- Require Proper Authorization: Event Log must belong to the current logged in user.
- Request
  - Method: PUT
  - URL: /api/notes/<int:note_id>
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "title": "My Note (Edited)",
      "body": "Note to self: my secret_crush is pshh you wish."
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
        "title": "My Note (Edited)",
        "body": "Note to self: my secret_crush is pshh you wish.",
        "created_at": "2022-10-23 17:15:07",
        "updated_at": "2022-10-26 09:01:39"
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
        "title": "Title is required",
        "body": "Note body is required",
      }
    }
    ```
- Error Response: Couldn't find a Note with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Note couldn't be found",
      "statusCode": 404
    }
    ```


### Delete a Note
Deletes an existing Note.

- Require Authentication: True
- Require Proper Authorization: Note must belong to the current logged in user.
- Request
  - Method: DELETE
  - URL: /api/notes/<int:note_id>
  - Body: None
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
- Error Response: Couldn't find a Note with the specified id
  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Note couldn't be found",
      "statusCode": 404
    }
    ```
