Property | Description | Note
----------- | ----------- | -----------
id | The default Django unique identifier
owner | The owner of the timetable
title | The title of the timetable
memo | The optional description of the timetable
year | The year of the timetable
semester | The semester of the timetable | One of '1학기', '여름학기', '2학기', '겨울학기'
bookmarked_at | The time when the timetable was bookmarked
lectures | The lectures which the timetable consists of

------------------------------------------------------------------------------------------------------

# List Resource
```
/ttrs/bookmarked-time-tables/
```
## Permissions
**Authenticated** user only <br>
**Student** only

## GET
Returns a list of bookmarked timetables of the requester

### Request & Response Examples
**Success** without params
```json
GET /ttrs/bookmarked-time-tables/
```
```json
HTTP/1.1 200 OK
Allow: GET, POST, HEAD, OPTIONS
Content-Length: 299
Content-Type: application/json
Date: Sun, 13 May 2018 17:57:19 GMT
Server: WSGIServer/0.2 CPython/3.5.2
Vary: Accept, Cookie
X-Frame-Options: SAMEORIGIN

[
    {
        "bookmarked_at": "2018-05-14T02:56:12.989776+09:00", 
        "id": 2, 
        "lectures": [
            283
        ], 
        "memo": "memo", 
        "owner": 47, 
        "semester": "여름학기", 
        "title": "tt1", 
        "year": 2018
    }, 
    {
        "bookmarked_at": "2018-05-14T02:57:15.732437+09:00", 
        "id": 3, 
        "lectures": [
            686, 
            923
        ], 
        "memo": "memo", 
        "owner": 47, 
        "semester": "1학기", 
        "title": "tt2", 
        "year": 2018
    }
]
```
**Success** with a param
```json
GET /ttrs/bookmarked-time-tables/?semester=여름학기
```

```json
HTTP/1.1 200 OK
Allow: GET, POST, HEAD, OPTIONS
Content-Length: 299
Content-Type: application/json
Date: Sun, 13 May 2018 17:57:19 GMT
Server: WSGIServer/0.2 CPython/3.5.2
Vary: Accept, Cookie
X-Frame-Options: SAMEORIGIN

[
    {
        "bookmarked_at": "2018-05-14T02:56:12.989776+09:00", 
        "id": 2, 
        "lectures": [
            283
        ], 
        "memo": "memo", 
        "owner": 47, 
        "semester": "여름학기", 
        "title": "tt1", 
        "year": 2018
    }, 
]
```

## POST
Creates a new bookmarked timetable of the requester and returns the timetable. <br>

### Params
Param | Description | Required | Note
----- | ----------- | -------- | ----
title | Title of the timetable | X | If null or blank set to default value; `f'{year}년 {semester}'`
memo | Memo of the timetable | X
lectures | List of ids of the lectures that belong to bookmarking timetable | O | Should not be an empty list. <br> The lectures should share same year and semester. <br>The entire time slots should not overlap.

### Request & Response Example
**Success**
```json
{
    "title": "tt", 
    "memo": "memo", 
    "lectures": [689]
}
```
```json
HTTP/1.1 201 Created
Allow: GET, POST, HEAD, OPTIONS
Content-Length: 149
Content-Type: application/json
Date: Sun, 13 May 2018 18:11:05 GMT
Server: WSGIServer/0.2 CPython/3.5.2
Vary: Accept, Cookie
X-Frame-Options: SAMEORIGIN

{
    "bookmarked_at": "2018-05-14T03:11:05.775527+09:00", 
    "id": 4, 
    "lectures": [
        689
    ], 
    "memo": "memo", 
    "owner": 47, 
    "semester": "1학기", 
    "title": "tt,", 
    "year": 2018
}
```
**Error**: field validation failes 1
```json
{
    "title": "", 
    "memo": "", 
    "lecures": []
}
```
```json
HTTP/1.1 400 Bad Request
Allow: GET, POST, HEAD, OPTIONS
Content-Length: 54
Content-Type: application/json
Date: Sun, 13 May 2018 18:14:30 GMT
Server: WSGIServer/0.2 CPython/3.5.2
Vary: Accept, Cookie
X-Frame-Options: SAMEORIGIN

{
    "lectures": [
        "There should be at least one lecture."
    ]
}

```

**Error**: field validation fails 2
```json
{
    "title": "tt",
    "memo": "memo",
    "lectures": [1, 689]
}
```
```json
HTTP/1.1 400 Bad Request
Allow: GET, POST, HEAD, OPTIONS
Content-Length: 54
Content-Type: application/json
Date: Sun, 13 May 2018 18:14:30 GMT
Server: WSGIServer/0.2 CPython/3.5.2
Vary: Accept, Cookie
X-Frame-Options: SAMEORIGIN

{
    "lectures": [
        "Lectures should share same year and semester."
    ]
}
```

**Error**: field validation fails 3
```json
{
    "title": "tt",
    "memo": "memo",
    "lectures": [689, 690]
}
```
```json
HTTP/1.1 400 Bad Request
Allow: GET, POST, HEAD, OPTIONS
Content-Length: 54
Content-Type: application/json
Date: Sun, 13 May 2018 18:14:30 GMT
Server: WSGIServer/0.2 CPython/3.5.2
Vary: Accept, Cookie
X-Frame-Options: SAMEORIGIN

{
    "lectures": [
        "All lectures should have distinct courses."
    ]
}
```

**Error**: field validation fails 4
```json
{
    "title": "tt",
    "memo": "memo",
    "lectures": [689,720]
}
```
```json
HTTP/1.1 400 Bad Request
Allow: GET, POST, HEAD, OPTIONS
Content-Length: 54
Content-Type: application/json
Date: Sun, 13 May 2018 18:14:30 GMT
Server: WSGIServer/0.2 CPython/3.5.2
Vary: Accept, Cookie
X-Frame-Options: SAMEORIGIN

{
    "lectures": [
        "Time slots of lectures should not overlap."
    ]
}
```

-------------------------------------------------------------------------------------------------------------------
# Detail Resource

```
/ttrs/bookmarked-time-tables/<int:my_time_table_id>/
```

## Permissions
**Authenticated** user only <br>
**Student** only

## GET
Returns a bookmarked timetime table corresponding to pk.

### Request & Response Example
**Success**
```json
GET /ttrs/my-time-tables/4/
```
```json
HTTP/1.1 200 OK
Allow: GET, PUT, PATCH, DELETE, HEAD, OPTIONS
Content-Length: 149
Content-Type: application/json
Date: Sun, 13 May 2018 18:39:18 GMT
Server: WSGIServer/0.2 CPython/3.5.2
Vary: Accept, Cookie
X-Frame-Options: SAMEORIGIN

{
    "bookmarked_at": "2018-05-14T03:11:05.775527+09:00", 
    "id": 4, 
    "lectures": [
        689
    ], 
    "memo": "memo,", 
    "owner": 47, 
    "semester": "1학기", 
    "title": "tt,", 
    "year": 2018
}
```

## PUT/PATCH
update a bookmarked timetable

### Params
Param | Descripion | Required | Note
----- | ---------- | -------- | ---- 
title | Title of the timetable | X | If null or blank, set to the default value; `f'{year}년 {semester}'`
memo | Memo of the timetable | X 
lectures | List of ids of the lectures that belong to the timetable | O | Sould not be empty list.<br>The lectures should belong to the same semester.<br>Any two lectures should not belong to the same course.<br> Any two timeslots should not overlap.

### Request & Response Examples
**Success **
```json
PUT /ttrs/bookmarked-time-tables/4/
{
    "title": "some other name", 
    "memo": "some other memo", 
    "lectures": [690]
```
```json
HTTP/1.1 200 OK
Allow: GET, PUT, PATCH, DELETE, HEAD, OPTIONS
Content-Length: 173
Content-Type: application/json
Date: Sun, 13 May 2018 18:46:47 GMT
Server: WSGIServer/0.2 CPython/3.5.2
Vary: Accept, Cookie
X-Frame-Options: SAMEORIGIN

{
    "bookmarked_at": "2018-05-14T03:11:05.775527+09:00", 
    "id": 4, 
    "lectures": [
        690
    ], 
    "memo": "some other memo,", 
    "owner": 47, 
    "semester": "1학기", 
    "title": "some other name,", 
    "year": 2018
}
```

## DELETE
Deletes a bookmarked timetable.

### Response Example
**Success**
```json
HTTP/1.1 204 No Content
Allow: GET, PUT, PATCH, DELETE, HEAD, OPTIONS
Content-Length: 0
Date: Sun, 13 May 2018 18:49:08 GMT
Server: WSGIServer/0.2 CPython/3.5.2
Vary: Accept, Cookie
X-Frame-Options: SAMEORIGIN

```