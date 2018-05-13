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
            683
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