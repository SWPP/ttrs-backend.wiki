The **`Student`** is custom user model that extends default Django `User` model.

Property | Description | Note
----------- | -------------- | --------------
id | The default Django unique identifier
username | The unique identifier of `User` model
password | The hashed password of the student
email | The email address of the student
grade | The University year of the student
college | The college which the student attends
department | The department which the student attends
major | The major which the student attends
not_recommends | The courses that the student does not want to take
my_time_tables | The time tables of the students | There should be only one my time table with certain year and semester.
bookmarked_time_tables | The time tables which the student bookmarked
received_time_tables | The time tables which the student received

----------------------------------------------------------------------------------------------------------------
# List Resource
```
/ttrs/students/
```
## Permissions
**Authenticated** user only (I don't sure if it is right permission.)

## GET
Returns a list of all current students

### Response Example
**Success**
```json
HTTP 200 OK
Allow: GET, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

[
    {
        "id": 4,
        "username": "user1",
        "password": "pbkdf2_sha256$100000$dHQ1upHqC0Yk$zzBJU9v8yU5O3saNdvxk9V7F0k1e2FN7Y6HMLktywWU=",
        "email": "user1@snu.ac.kr",
        "grade": 1,
        "college": 1,
        "department": 19,
        "major": null,
        "not_recommends": [],
        "my_time_tables": [
            22,
            27
        ],
        "bookmarked_time_tables": [
            18
        ],
        "received_time_tables": []
    },
    {
        "id": 5,
        "username": "user2",
        "password": "pbkdf2_sha256$100000$I64GpoqqaVUW$z9s1T0Bcs3SUfl3AFpe75w40XoJMP+6Hfg1m4+srdCk=",
        "email": "user2@snu.ac.kr",
        "grade": 3,
        "college": 11,
        "department": null,
        "major": null,
        "not_recommends": [],
        "my_time_tables": [
            28,
            29
        ],
        "bookmarked_time_tables": [],
        "received_time_tables": [
            20
        ]
    }
]
```

--------------------------------------------------------------------------------------------------------------
# Create Resource
```
/ttrs/students/signup/
```
## Permissions
**Allow Any** user

## POST
Creates a new student and returns the new student instance.

### Params
Param | Description | Required | Note
-- | -- | -- | --
username | Username which identifies the student | O
password | (unhashed) Password of the student | O | Must be unhashed password or validation function will hash the already hashed password again.
email | Email address of the student | O | The host must be 'snu.ac.kr'
grade | University year of the student | O
college | College id of the student | O
department | Department id of the student | X | The department must belong to the college
major | Major id of the student | X | The major must belong to the department

### Request & Response Example
**Success**
```json
{
    "username": "user3",
    "password": "!Q@W#E$R",
    "email": "user3@snu.ac.kr",
    "grade": 2,
    "college": 1,
    "department": null,
    "major": null
}
```
```json
HTTP 201 Created
Allow: POST, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "id": 10,
    "username": "user3",
    "password": "pbkdf2_sha256$100000$AcLDQdBecCjq$2aO6omPwI+VoPuENp1Hf6GrjcVS6ejEStrwlZQR9yiY=",
    "email": "user3@snu.ac.kr",
    "grade": 2,
    "college": 1,
    "department": null,
    "major": null,
    "not_recommends": [],
    "my_time_tables": [],
    "bookmarked_time_tables": [],
    "received_time_tables": []
}
```

**Error**: password validation fails
```json
{
    "username": "user4",
    "password": "asdf",
    "email": "user4@snu.ac.kr",
    "grade": 3,
    "college": 1
}
```
```json
HTTP 400 Bad Request
{
    "password": [
        "This password is too short. It must contain at least 8 characters.",
        "This password is too common."
    ]
}
```

**Error**: Fields requirement fails
```json
{
    "username": "",
    "password": "",
    "email": "",
    "grade": null,
    "college": null,
    "department": null,
    "major": null
}
```
```json
HTTP 400 Bad Request
{
    "college": [
        "This field may not be null."
    ],
    "grade": [
        "This field may not be null."
    ],
    "password": [
        "This field may not be blank."
    ],
    "username": [
        "This field may not be blank."
    ],
    "email": [
        "This field may not be blank."
    ]
}
```

----------------------------------------------------------------------------------------------------------------------------
# Detail Resource

```
/ttrs/students/my/
```

## Permissions
**Authenticated** user only <br>
**Student** only

## GET
Returns the student who is the requester.

### Response Example
**Success**
```json
HTTP 200 OK
Allow: GET, PUT, PATCH, DELETE, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "id": 4,
    "username": "user1",
    "password": "pbkdf2_sha256$100000$dHQ1upHqC0Yk$zzBJU9v8yU5O3saNdvxk9V7F0k1e2FN7Y6HMLktywWU=",
    "email": "user1@snu.ac.kr",
    "grade": 1,
    "college": 1,
    "department": 19,
    "major": null,
    "not_recommends": [],
    "my_time_tables": [
        22,
        27
    ],
    "bookmarked_time_tables": [
        18
    ],
    "received_time_tables": []
}
```

**Error**: Requester is not a student
```json
HTTP 403 Forbidden
Allow: GET, PUT, PATCH, DELETE, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "detail": "You do not have permission to perform this action."
}
```

## PUT
Replace whole information of the student and return the student

### Params
Param | Description | Required | Note
-- | -- | -- | --
username | Username which identifies the student | O
password | (unhashed) Password of the student | O | Must be unhashed password or validation function will hash the already hashed password again.
email | Email address of the student | O | The host must be 'snu.ac.kr'
grade | University year of the student | O
college | College id of the student | O
department | Department id of the student | X | The department must belong to the college
major | Major id of the student | X | The major must belong to the department

### Request & Response Example
Similar to **[List Resource POST](#request--response-example)**

## PATCH
Update partial information of the student and return the student

### Params
Param | Description | Note
-- | -- | --
username | Username which identifies the student
password | (unhashed) Password of the student | Must be unhashed password or validation function will hash the already hashed password again.
email | Email address of the student | The host must be 'snu.ac.kr'
grade | University year of the student
college | College id of the student
department | Department id of the student | The department must belong to the college
major | Major id of the student | The major must belong to the department

### Request & Response Example
**Success**
```json
{
    "username": "user9",
    "email": "user1@snu.ac.kr",
    "grade": 4,
    "department": null
}
```
```json
HTTP 200 OK
Allow: GET, PUT, PATCH, DELETE, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "id": 4,
    "username": "user9",
    "password": "pbkdf2_sha256$100000$dHQ1upHqC0Yk$zzBJU9v8yU5O3saNdvxk9V7F0k1e2FN7Y6HMLktywWU=",
    "email": "user1@snu.ac.kr",
    "grade": 4,
    "college": 1,
    "department": null,
    "major": null,
    "not_recommends": [],
    "my_time_tables": [
        22,
        27
    ],
    "bookmarked_time_tables": [
        18
    ],
    "received_time_tables": []
}
```

## DELETE
Deletes the student.

### Response Example
**Success**
```json
HTTP 204 No Content
```
