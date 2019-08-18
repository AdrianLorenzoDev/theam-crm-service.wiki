# **/api/customers - Customer administration service**

Serves functionalities for managing customer information.

* Create customers
* Read customers information
* Update customers information
* Delete customers

***

## Methods

### GET method - /api/customers

**Return all customers information.**

Response (Status: 200 OK):

```
[
  {
    "id": long,
    "name": "string",
    "surname": "string",
    "image": "string",
    "createdByName": "string",
    "modifiedByName": "string"
  }
  {
     ...
  }
]
```

### GET method - /api/customers/{id}

**Return the customer information, found by provided id.**

Response (Status: 200 OK):

```
{
  "id": long,
  "name": "string",
  "surname": "string",
  "image": "string",
  "createdByName": "string",
  "modifiedByName": "string"
}
```

### POST method - /api/customers/

**Creates customer.**

Required body data (content type: application/json):

```
  {
    "name": "string",
    "surname": "string",
    "image": "string"
  }
```

Response (Status: 201 CREATED):

```
id
```

### PUT method - /api/customers/

**Edits customer provided.**

Required body data (content type: application/json):

```
  {
    "id": "long"
    "name": "string",
    "surname": "string",
    "image": "string"
  }
```

Response (Status: 200 OK):

```
None
```

### DELETE method - /api/customers/{id}

**Delete the customer specified by provided id.**

Response (Status: 200 OK):

```
None
```