Property | Description | Note
----------- | ----------- | -----------
id | The default Django unique identifier
owner | The owner of the timetable
sender | The sender of the timetable
title | The title of the timetable
memo | The optional description of the timetable
year | The year of the timetable
semester | The semester of the timetable | One of '1학기', '여름학기', '2학기', '겨울학기'
sent_at | The time the timetable was sent
received_at | The time the timetable was received
lectures | The lectures which the timetable consists of

------------------------------------------------------------------------------------------------------

# List Resource
```
/ttrs/received-time-tables/
```
## Permissions
**Authenticated** user only <br>
**Student** only

## GET
Returns a list of received timetables of the requester

### Request & Response Examples
**Success** without params
```json
GET /ttrs/received-time-tables/
```
```json
HTTP/1.1 200 OK
Allow: GET, HEAD, OPTIONS
Content-Length: 220
Content-Type: application/json
Date: Mon, 14 May 2018 10:08:56 GMT
Server: WSGIServer/0.2 CPython/3.5.2
Vary: Accept, Cookie
X-Frame-Options: SAMEORIGIN

[
    {
        "id": 6, 
        "lectures": [
            681
        ], 
        "memo": "memo to send", 
        "owner": 47, 
        "received_at": "2018-05-14T19:08:06.639031+09:00", 
        "semester": "1학기", 
        "sender": 48, 
        "sent_at": "2018-05-14T19:07:05.729694+09:00", 
        "title": "tt to send", 
        "year": 2018
    }
]
```
**Success** with a param
```json
GET /ttrs/received-time-tables/?year=2018
```
```json
HTTP/1.1 200 OK
Allow: GET, HEAD, OPTIONS
Content-Length: 220
Content-Type: application/json
Date: Mon, 14 May 2018 10:09:53 GMT
Server: WSGIServer/0.2 CPython/3.5.2
Vary: Accept, Cookie
X-Frame-Options: SAMEORIGIN

[
    {
        "id": 6, 
        "lectures": [
            681
        ], 
        "memo": "memo to send", 
        "owner": 47, 
        "received_at": "2018-05-14T19:08:06.639031+09:00", 
        "semester": "1학기", 
        "sender": 48, 
        "sent_at": "2018-05-14T19:07:05.729694+09:00", 
        "title": "tt to send", 
        "year": 2018
    }
]
```
---------------------------------------------------------------------------------------------------------------
# Detail Resource

```
/ttrs/received-time-tables/<int:received_time_table_id>/
```

## Permissions
**Authenticated** user only <br>
**Student** only

## GET
Returns a bookmarked timetable corresponding to pk.

### Request & Response Example
**Success**
```json
GET /ttrs/received-time-tables/6/
```
```json
HTTP/1.1 200 OK
Allow: GET, DELETE, HEAD, OPTIONS
Content-Length: 218
Content-Type: application/json
Date: Mon, 14 May 2018 10:13:55 GMT
Server: WSGIServer/0.2 CPython/3.5.2
Vary: Accept, Cookie
X-Frame-Options: SAMEORIGIN

{
    "id": 6, 
    "lectures": [
        681
    ], 
    "memo": "memo to send", 
    "owner": 47, 
    "received_at": "2018-05-14T19:08:06.639031+09:00", 
    "semester": "1학기", 
    "sender": 48, 
    "sent_at": "2018-05-14T19:07:05.729694+09:00", 
    "title": "tt to send", 
    "year": 2018
}
```

## DELETE
Deletes a received time_table.

### Response Example
**Success**
```json
HTTP/1.1 204 No Content
Allow: GET, DELETE, HEAD, OPTIONS
Content-Length: 0
Date: Mon, 14 May 2018 10:16:22 GMT
Server: WSGIServer/0.2 CPython/3.5.2
Vary: Accept, Cookie
X-Frame-Options: SAMEORIGIN

```

---------------------------------------------------------------------------------------------------------------
# Receive

```
/ttrs/received-time-tables/<int:received_time_table_id>/receive/
```

## Permissions
**Authenticated** user only <br>
**Student** only

## GET
Actually receives(`received_at` field is initialized) a timetable from another student and returns that time table.

### Request & Response Example
**Success**
```json
GET /ttrs/received-time-tables/2800/receive/
```
```json
HTTP 200 OK
Allow: GET, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "id": 2800,
    "sender": "stu1",
    "title": "2018년 1학기",
    "memo": "",
    "year": 2018,
    "semester": "1학기",
    "sent_at": "2018-05-28T22:07:42.802532+09:00",
    "received_at": "2018-05-28T22:10:46.115845+09:00",
    "owner": 40,
    "lectures": [
        10963
    ]
}
```
