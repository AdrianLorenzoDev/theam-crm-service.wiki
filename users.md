# **/api/users - User administration service**

Serves functionalities for managing user information.

* Create users
* Read users information
* Update users information
* Delete users

***

## Methods

### GET method - /api/users

**Return all users information.**

Response (Status: 200 OK):

```
[
  {
    "id": long,
    "username": "string",
    "password": "string",
    "deleted": "boolean",
    "userRole": "string"
  }
  {
     ...
  }
]
```

### GET method - /api/users/{username}

**Return the user information, found by provided username.**

Response (Status: 200 OK):

```
{
  "id": long,
  "username": "string",
  "password": "string",
  "deleted": "boolean",
  "userRole": "string"
}
```

### POST method - /api/users/

**Creates user**

Required body data (content type: application/json):

```
{
  "username": "string",
  "password": "string",
  "deleted": "boolean",
  "userRole": "string"
}
```

Response (Status: 201 CREATED):

```
None
```

### PUT method - /api/users/

**Edit user**

Required body data (content type: application/json):

```
{
  "username": "string",
  "password": "string",
  "deleted": "boolean",
  "userRole": "string"
}
```

Response (Status: 200 OK):

```
None
```

### DELETE method - /api/users/{id}

**Delete the user specified by provided id.**

Response (Status: 200 OK):

```
None
```