Property | Description | Note
----------- | -------------- | -------------------
id | The default Django unique identifier
rate | The rate which the author gave to the lecture
like_it | The number of times received 'like it' from other students
author | The student who wrote the evaluation
comment | The comment which the author leaved | Must not be empty
lecture | The lecture the student evaluated

----------------------------------------------------------------------------------------------------------------
# List Resource
```
/ttrs/evaluations/
```
## Permissions
**Authenticated** user only <br>
**Student** or read-only

## GET
Returns a list of evaluations

### Request & Response Example
**Success** without params
```json
GET /ttrs/evaluations/
```
```json
HTTP 200 OK
Allow: GET, POST, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

[
    {
        "id": 1,
        "rate": 10,
        "like_it": 44,
        "author": 2,
        "comment": "gg",
        "lecture": 1
    },
    {
        "id": 2,
        "rate": 2,
        "like_it": 39,
        "author": 2,
        "comment": "ggd",
        "lecture": 2
    }
]
```

**Success** with a param
```json
GET /ttrs/evaluations/?lecture__course__name__contains=조각가
```
```json
HTTP 200 OK
Allow: GET, POST, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

[
    {
        "id": 1,
        "rate": 10,
        "like_it": 44,
        "author": 2,
        "comment": "gg",
        "lecture": 1
    }
]
```

## POST
Creates a new evaluation and returns the instance

### Params
Param | Description | Required | Note
-- | -- | -- | --
rate | Rate of the evaluation | O | Must be an integer between 1 and 10 inclusive
comment | Comment of the evaluation | O | Must not be empty string
lecture | Id of the evaluated lecture | O

### Request & Response Example
**Success**
```json
{
    "rate": 10,
    "comment": "asdf",
    "lecture": 3
}
```
```json
HTTP 201 Created
Allow: GET, POST, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "id": 4,
    "rate": 10,
    "like_it": 0,
    "author": 2,
    "comment": "asdf",
    "lecture": 3
}
```

**Error**: field validation fails
```json
{
    "rate": 11,
    "comment": "",
    "lecture": null
}
```
```json
HTTP 400 Bad Request
Allow: GET, POST, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "lecture": [
        "This field may not be null."
    ],
    "comment": [
        "This field may not be blank."
    ],
    "rate": [
        "The rate should be an integer between 1 and 10, inclusive."
    ]
}
```

-------------------------------------------------------------------------------------------------------------------
# Detail Resource

```
/ttrs/evaluations/<int:evaluation_id>/
```

## Permissions
**Authenticated** user only <br>
**Student** or read-only

## GET
Returns the evaluation

### Request & Response Example
**Success**
```json
GET /ttrs/evaluations/4/
```
```json
HTTP 200 OK
Allow: GET, PUT, PATCH, DELETE, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "id": 4,
    "rate": 10,
    "like_it": 0,
    "author": 2,
    "lecture": 3,
    "comment": "asdf"
}
```

## PUT
Replace whole data of the evaluation

### Params
Param | Description | Required | Note
-- | -- | -- | --
rate | Rate of the evaluation | O | Must be an integer between 1 and 10 inclusive
comment | Comment of the evaluation | O | Must not be empty string

### Request & Response Example
**Success**
```json
{
    "rate": 9,
    "comment": "asdfghjkl"
}
```
```json
HTTP 200 OK
Allow: GET, PUT, PATCH, DELETE, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "id": 4,
    "rate": 9,
    "like_it": 0,
    "author": 2,
    "lecture": 3,
    "comment": "asdfghjkl"
}
```

## PATCH
Update partial data of the evaluation

### Params
Param | Description | Note
-- | -- | --
rate | Rate of the evaluation | Must be an integer between 1 and 10 inclusive
comment | Comment of the evaluation | Must not be empty string

### Request & Response Example
**Success**
```json
{
    "rate": 2
}
```
```json
HTTP 200 OK
Allow: GET, PUT, PATCH, DELETE, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "id": 4,
    "rate": 2,
    "like_it": 0,
    "author": 2,
    "lecture": 3,
    "comment": "asdfghjkl"
}
```

## DELETE
Deletes the evaluation

### Response Example
**Success**
```json
HTTP 204 No Content
```

------------------------------------------------------------------------------------------------------------
# Like It

```
/ttrs/evaluations/<int:evaluation_id>/likeit/
```

## Permissions
**Authenticated** user only <br>
The requester should be **Student** and _not_ be **author** of the evaluation

## GET
Increase the 'like it' of the evaluation by 1 and returns the instance <br>
If the requester already have increased 'like it' of the evaluation, there will be no effect.

### Request & Response Example
**Success**
```json
GET /ttrs/evaluations/3/likeit/
```
```json
HTTP 200 OK
Allow: GET, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "id": 3,
    "rate": 4,
    "like_it": 9,
    "author": 3,
    "lecture": 1,
    "comment": "zz"
}
```

**Error**: The requester is the author of the evaluation
```json
GET /ttrs/evaluations/1/likeit/
```
```json
HTTP 403 Forbidden
Allow: GET, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "detail": "You do not have permission to perform this action."
}
```

## DELETE
Decrease the 'like it' of the evaluation by 1 and returns the instance <br>
If the requester haven't increased 'like it' of the evaluation yet, there will be no effect.

### Request & Response Example
**Success**
```json
DELETE /ttrs/evaluations/3/likeit/
```
```json
HTTP 200 OK
Allow: GET, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "id": 3,
    "rate": 4,
    "like_it": 8,
    "author": 3,
    "lecture": 1,
    "comment": "zz"
}
```

**Error**: The requester is the author of the evaluation
```json
DELETE /ttrs/evaluations/1/likeit/
```
```json
HTTP 403 Forbidden
Allow: GET, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "detail": "You do not have permission to perform this action."
}
```
