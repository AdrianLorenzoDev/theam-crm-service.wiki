# **/api/images - Image storage service**

Serves **image storage** functionality. **Only allows image uploads**: not other files allowed.

***

## Methods

### GET method - /api/images/{filename}

**Return image found by provided filename.**

Response (Status: 200 OK):

```
Image
```

### POST method - /api/images/

**Upload provided image.**

Required body data (ContentType: FormData):

```
file : MultiPartFile
```

Response (Status: 201 CREATED):

```
{
  "contentType": "string",
  "filename": "string",
  "size": 0,
  "uri": "string"
}
```

### DELETE method - /api/images/{filename}

**Delete image found by provided filename.**

Response (Status: 200 OK):

```
None
```