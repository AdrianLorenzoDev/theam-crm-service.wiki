# **/api/customers - Customer administration service**

Serves functionalities for managing customer information.

* Create customers
* Read customers information
* Update customers information
* Delete customers

***

## Methods

### GET method - /api/customers

**Return all customers information**

Response:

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

**Return the customer information, found by provided id**

Response:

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

**Creates customer**

Required body data (content type: application/json):

```
  {
    "name": "string",
    "surname": "string",
    "image": "string"
  }
```

Response:

```
id
```

### PUT method - /api/customers/

**Edit customer**

Required body data (content type: application/json):

```
  {
    "id": "long"
    "name": "string",
    "surname": "string",
    "image": "string"
  }
```

### DELETE method - /api/customers/{id}

**Delete the customer specified by provided id**

