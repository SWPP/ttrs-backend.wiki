Property | Description | Note
----------- | -------------- | -------------------
id | The default Django unique identifier
owner | The owner of the time table
title | The title of the time table
memo | The optional description of the time table
year | The year of the time table
semester | The semester of the time table | One of '1학기', '여름학기', '2학기', '겨울학기'
modified_at | The time when the time table was modified recently
lectures | The lectures which the time table has

----------------------------------------------------------------------------------------------------------------
# List Resource
```
/ttrs/my-time-tables/
```
## Permissions
**Authenticated** user only <br>
**Student** only

## GET
Returns a list of my time tables of the requester

### Request & Response Example
**Success** without params
```json
GET /ttrs/my-time-tables/
```
```json
HTTP 200 OK
Allow: GET, POST, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

[
    {
        "id": 28,
        "title": "table 1",
        "memo": "memo",
        "year": 2018,
        "semester": "여름학기",
        "modified_at": "2018-05-13T02:37:45.634103+09:00",
        "owner": 5,
        "lectures": [
            4,
            51
        ]
    },
    {
        "id": 29,
        "title": "table 2",
        "memo": "",
        "year": 2018,
        "semester": "1학기",
        "modified_at": "2018-05-13T02:38:06.666868+09:00",
        "owner": 5,
        "lectures": [
            374,
            470
        ]
    }
]
```

**Success** with a param
```json
GET /ttrs/my-time-tables/?semester=여름학기
```
```json
HTTP 200 OK
Allow: GET, POST, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

[
    {
        "id": 28,
        "title": "table 1",
        "memo": "memo",
        "year": 2018,
        "semester": "여름학기",
        "modified_at": "2018-05-13T02:37:45.634103+09:00",
        "owner": 5,
        "lectures": [
            4,
            51
        ]
    }
]
```

## POST
Creates a new my time table of the requester and returns the time table. <br>
If the student have a time table with given year and semester already, the existing time table will be overwritten by new time table.

### Params
Param | Description | Required | Note
-- | -- | -- | --
title | Title of the time table | X | If null or blank, set to default value, `f'{year}년 {semester}'`
memo | Memo of the time table | X
lectures | List of id of the lectures which will be belong to the time table | O | Should not be empty list<br>The lectures should share same year and semester<br>The courses of the lectures should not share same course<br>The entire time slots should not overlap

### Request & Response Example
**Success**
```json
{
    "title": "table 3",
    "memo": "",
    "lectures": [2, 31]
}
```
```json
HTTP 201 Created
Allow: GET, POST, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "id": 2778,
    "title": "table 3",
    "memo": "",
    "year": 2018,
    "semester": "여름학기",
    "modified_at": "2018-05-13T02:47:37.239834+09:00",
    "owner": 5,
    "lectures": [
        2,
        31
    ]
}
```

**Error**: field validation fails 1
```json
{
    "title": "",
    "memo": "",
    "lectures": []
}
```
```json
HTTP 400 Bad Request
Allow: GET, POST, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "title": [
        "This field may not be blank."
    ],
    "lectures": [
        "There should be at least one lecture."
    ]
}
```

**Error**: field validation fails 2
```json
{
    "title": "table 4",
    "memo": "",
    "lectures": [1, 3234]
}
```
```json
HTTP 400 Bad Request
Allow: GET, POST, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "lectures": [
        "Lectures should share same year and semester."
    ]
}
```

**Error**: field validation fails 3
```json
{
    "title": "table 4",
    "memo": "",
    "lectures": [1, 3]
}
```
```json
HTTP 400 Bad Request
Allow: GET, POST, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "lectures": [
        "All lectures should have distinct courses."
    ]
}
```

**Error**: field validation fails 4
```json
{
    "title": "table 4",
    "memo": "",
    "lectures": [10, 20, 30, 40, 50, 60]
}
```
```json
HTTP 400 Bad Request
Allow: GET, POST, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "lectures": [
        "Time slots of lectures should not overlap."
    ]
}
```

-------------------------------------------------------------------------------------------------------------------
# Detail Resource

```
/ttrs/my-time-tables/<int:my_time_table_id>/
```

## Permissions
**Authenticated** user only <br>
**Student** only

## GET
Returns the my time table

### Request & Response Example
**Success**
```json
GET /ttrs/my-time-tables/2779/
```
```json
HTTP 200 OK
Allow: GET, PUT, PATCH, DELETE, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "id": 2779,
    "title": "table 4",
    "memo": "",
    "year": 2018,
    "semester": "여름학기",
    "modified_at": "2018-05-13T02:54:26.500938+09:00",
    "owner": 5,
    "lectures": [
        1
    ]
}
```

## PUT/PATCH
update my time table

### Params
Param | Description | Required | Note
-- | -- | -- | --
title | Title of the time table | X | If null or blank, set to default value, `f'{year}년 {semester}'`
memo | Memo of the time table | X
lectures | List of id of the lectures which will be belong to the time table | O | Should not be empty list<br>The lectures should share same year and semester<br>The courses of the lectures should not share same course<br>The entire time slots should not overlap

### Request & Response Example
**Success**
```json
PUT /ttrs/my-time-tables/2779/
{
    "title": "new table 4",
    "memo": "memo",
    "lectures": [
        2
    ]
}
```
```json
HTTP 200 OK
Allow: GET, PUT, PATCH, DELETE, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "id": 2779,
    "title": "new table 4",
    "memo": "memo",
    "year": 2018,
    "semester": "여름학기",
    "modified_at": "2018-05-13T02:57:31.223857+09:00",
    "owner": 5,
    "lectures": [
        2
    ]
}
```

## DELETE
Deletes the my time table

### Response Example
**Success**
```json
HTTP 204 No Content
```
