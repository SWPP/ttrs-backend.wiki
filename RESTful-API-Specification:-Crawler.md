The **`Crawler`** represents a crawling task.

Property | Description | Note
----------- | -------------- | ---
id | The default Django unique identifier
status | The status and progress of the crawling task | Starts with one of ['creating', 'running', 'finished'] or is  error message
year | The year for which the task crawls
semester | The semester for which the task crawls | One of '1학기', '여름학기', '2학기', '겨울학기'
started | The time when the crawling task started

----------------------------------------------------------------------------------------------------------------
# List Resource
```
/manager/crawlers/
```
## Permissions
**Authenticated Admin** user only

## GET
Returns a list of all crawling tasks

### Response Example
**Success**
```json
HTTP 200 OK
[
    {
        "id": 1,
        "status": "finished 349",
        "semester": "1학기",
        "started": "2018-05-05T20:11:35.921423+09:00",
        "year": "2018"
    },
    {
        "id": 4,
        "status": "Message: no such element: Unable to loca...(omitted because of long unnecessary content)",
        "semester": "여름학기",
        "started": "2018-05-06T18:06:35.550563+09:00",
        "year": "2016"
    },
    {
        "id": 5,
        "status": "running 3/349",
        "semester": "1학기",
        "started": "2018-05-06T18:07:04.613422+09:00",
        "year": "2016"
    }
]
```

**Error**: Authentication succeed but permission fails (not admin user)
```json
HTTP 403 Forbidden
{
    "detail": "You do not have permission to perform this action."
}
```

## POST
Creates a new crawling task and returns the new crawling task

**IMPORTANT**: you should post a request to the development server not distributed server, or the crawling task will fails.

**Note**: The server will run the crawling task on background, and automatically update its status to the database.

### Params
Param | Description | Required | Note
-- | -- | -- | --
year | Year for which the task will crawls | O | Plane text, not integer
semester | Semester for which the task will crawls | O | Must be one of ['1학기', '여름학기', '2학기', '겨울학기']

### Request & Response Example
**Success**
```json
{
    "semester": "겨울학기",
    "year": "2017"
}
```
```json
HTTP 201 Created
{
    "id": 6,
    "status": "creating",
    "semester": "겨울학기",
    "started": "2018-05-06T18:19:39.206872+09:00",
    "year": "2017"
}
```

**Error**: semester is invalid
```json
{
    "semester": "3학기",
    "year": "2017"
}
```
```json
HTTP 400 Bad Request
{
    "semester": [
        "\"3학기\" is not a valid choice."
    ]
}
```

-------------------------------------------------------------------------------------------------------------------
# Detail Resource

```
/manager/crawlers/<int:crawler_id>/
```

## Permissions
**Authenticated Admin** user only

## GET
Returns the crawler task

### Response Example
**Success**
```json
HTTP 200 OK
{
    "id": 1,
    "status": "finished 349",
    "semester": "1학기",
    "year": "2018",
    "started": "2018-05-05T20:11:35.921423+09:00"
}
```

## PUT/PATCH
Cancel the crawling task.
After a few seconds of request, the status of the crawling task will become 'canceled'

**Notice**: This request just stop the crawler. Therefore, there might be already saved instances to the database.

### Params
There is no parameters

### Request & Response Example
```json
{
}
```
```json
HTTP 200 OK
{
    "id": 5,
    "status": "running 263/349",
    "semester": "1학기",
    "year": "2016",
    "started": "2018-05-06T18:07:04.613422+09:00"
}
```
After several seconds... by a request of GET,
```json
HTTP 200 OK
{
    "id": 5,
    "status": "canceled 265/349",
    "semester": "1학기",
    "year": "2016",
    "started": "2018-05-06T18:07:04.613422+09:00"
}
```

## DELETE
Cancel the crawling task and deletes the task from the database.

This completely includes the behaviours of [PUT/PATCH](#putpatch) request.

**Not recommended**: Deleting a crawler is like deleting a log of crawling tasks.

### Response Example
**Success**
```json
HTTP 204 No Content
```
