Property | Description | Note
----------- | -------------- | -------------------
id | The default Django unique identifier
rate | The rate which the author gave to the lecture
like_it | The students who sended 'like it' to the evaluation | Can not include the author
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
        "author": 2,
        "rate": 1,
        "like_it": [
            3,
            4
        ],
        "comment": "1111",
        "lecture": 1
    },
    {
        "id": 2,
        "author": 3,
        "rate": 2,
        "like_it": [
            4
        ],
        "comment": "2222",
        "lecture": 18
    },
    {
        "id": 3,
        "author": 4,
        "rate": 3,
        "like_it": [],
        "comment": "3333",
        "lecture": 20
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
        "author": 2,
        "rate": 1,
        "like_it": [
            3,
            4
        ],
        "lecture": 1,
        "comment": "1111"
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
    "rate": 3,
    "comment": "asdf",
    "lecture": 1
}
```
```json
HTTP 201 Created
Allow: GET, POST, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "id": 4,
    "author": 3,
    "rate": 3,
    "like_it": [],
    "comment": "asdf",
    "lecture": 1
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
The requester should be the **author** of the evaluation, or read-only

## GET
Returns the evaluation

### Request & Response Example
**Success**
```json
GET /ttrs/evaluations/2/
```
```json
HTTP 200 OK
Allow: GET, PUT, PATCH, DELETE, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "id": 2,
    "author": 3,
    "rate": 2,
    "like_it": [
        4
    ],
    "lecture": 18,
    "comment": "2222"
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
PUT /ttrs/evaluations/2/
{
    "rate": 4,
    "comment": "22223333"
}
```
```json
HTTP 200 OK
Allow: GET, PUT, PATCH, DELETE, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "id": 2,
    "author": 3,
    "rate": 4,
    "like_it": [
        4
    ],
    "lecture": 18,
    "comment": "22223333"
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
PATCH /ttrs/evaluations/2/
{
    "comment": "222233334444"
}
```
```json
HTTP 200 OK
Allow: GET, PUT, PATCH, DELETE, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "id": 2,
    "author": 3,
    "rate": 4,
    "like_it": [
        4
    ],
    "lecture": 18,
    "comment": "222233334444"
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
Do 'like it' of the evaluation and returns the instance <br>
If the requester already have done 'like it' of the evaluation, there will be no effect.

### Request & Response Example
**Success**
```json
GET /ttrs/evaluations/1/likeit/
```
```json
HTTP 200 OK
Allow: GET, DELETE, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "id": 1,
    "author": 2,
    "rate": 1,
    "like_it": [
        3,
        4
    ],
    "lecture": 1,
    "comment": "1111"
}
```

**Error**: The requester is the author of the evaluation
```json
GET /ttrs/evaluations/2/likeit/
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
Cancel 'like it' of the evaluation and returns the instance <br>
If the requester have not done 'like it' of the evaluation, there will be no effect.

### Request & Response Example
**Success**
```json
DELETE /ttrs/evaluations/1/likeit/
```
```json
HTTP 200 OK
Allow: GET, DELETE, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "id": 1,
    "author": 2,
    "rate": 1,
    "like_it": [
        4
    ],
    "lecture": 1,
    "comment": "1111"
}
```
