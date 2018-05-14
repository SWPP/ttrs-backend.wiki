## Permissions
**Authenticated** user only <br>
**Student** only
# Copy-to-my
```
/ttrs/time-tables/copy-to-my/
```
## POST
Copy a time table to the requester's time table.

### Request & Response Examples
**Success**
```json
POST ttrs/time-tables/copy-to-my/
{
    "time_table_id": 8
}
```
```json
HTTP/1.1 201 Created
Allow: POST, OPTIONS
Content-Length: 24
Content-Type: application/json
Date: Mon, 14 May 2018 10:55:22 GMT
Server: WSGIServer/0.2 CPython/3.5.2
Vary: Accept, Cookie
X-Frame-Options: SAMEORIGIN

{
    "created_time_table": 9
}
```
**Error**
```json
POST ttrs/time-tables/copy-to-my/
{
    "time_table_id": 8
}
```
```json
HTTP/1.1 400 Bad Request
Allow: POST, OPTIONS
Content-Length: 52
Content-Type: application/json
Date: Mon, 14 May 2018 11:04:30 GMT
Server: WSGIServer/0.2 CPython/3.5.2
Vary: Accept, Cookie
X-Frame-Options: SAMEORIGIN

{
    "time_table_id": [
        "You can send only your tables."
    ]
}
```

# Bookmark
```
/ttrs/time-tables/bookmark/
```
## POST
Bookmark a time table.

### Request & Response Examples
**Success**
```json
HTTP/1.1 201 Created
Allow: POST, OPTIONS
Content-Length: 25
Content-Type: application/json
Date: Mon, 14 May 2018 11:00:09 GMT
Server: WSGIServer/0.2 CPython/3.5.2
Vary: Accept, Cookie
X-Frame-Options: SAMEORIGIN

{
    "created_time_table": 10
}
```
**Error**
```json
POST ttrs/time-tables/bookmark/
{
    "time_table_id": 8
}
```
```json
HTTP/1.1 400 Bad Request
Allow: POST, OPTIONS
Content-Length: 52
Content-Type: application/json
Date: Mon, 14 May 2018 11:06:45 GMT
Server: WSGIServer/0.2 CPython/3.5.2
Vary: Accept, Cookie
X-Frame-Options: SAMEORIGIN

{
    "time_table_id": [
        "You can send only your tables."
    ]
}
```
# Send
```
/ttrs/time-tables/send/
```
## POST
Send requester's time table to another student.

### Request & Response Examples
**Success**
```json
POST ttrs/time-tables/send/
{
    "time_table_id": 7,
    "receiver_name": "stu1"
}
```
```json
HTTP/1.1 201 Created
Allow: POST, OPTIONS
Content-Length: 24
Content-Type: application/json
Date: Mon, 14 May 2018 10:55:22 GMT
Server: WSGIServer/0.2 CPython/3.5.2
Vary: Accept, Cookie
X-Frame-Options: SAMEORIGIN

{
    "created_time_table": 8
}
```
**Error**
```json
POST ttrs/time-tables/send/
{
    "time_table_id": 8
}
```
```json
HTTP/1.1 400 Bad Request
Allow: POST, OPTIONS
Content-Length: 96
Content-Type: application/json
Date: Mon, 14 May 2018 11:02:21 GMT
Server: WSGIServer/0.2 CPython/3.5.2
Vary: Accept, Cookie
X-Frame-Options: SAMEORIGIN

{
    "receiver_name": [
        "This field is required."
    ], 
    "time_table_id": [
        "You can send only your tables."
    ]
}
```