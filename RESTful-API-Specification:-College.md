Property | Description | Note
----------- | -------------- | ------------------------------
id | The default Django unique identifier
name | The name of the college
departments | The departments which belong to the college

----------------------------------------------------------------------------------------------------------------
# List Resource
```
/ttrs/colleges/
```
## Permissions
**Authenticated** user only

## GET
Returns a list of all colleges with the name

### Request & Response Example
**Success** with no params
```json
GET /ttrs/colleges/
```
```json
HTTP 200 OK
Allow: GET, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

[
    {
        "id": 23,
        "name": "미술대학"
    },
    {
        "id": 24,
        "name": "음악대학"
    },
    {
        "id": 25,
        "name": "인문대학"
    },
    ...
]
```

-------------------------------------------------------------------------------------------------------------------
# Instance Resource

```
/ttrs/colleges/<int:college_id>/
```

## Permissions
**Authenticated** user only

## GET
Returns the course with the departments

### Request & Response Example
**Success**
```json
GET /ttrs/colleges/23/
```
```json
HTTP 200 OK
Allow: GET, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "id": 23,
    "departments": [
        {
            "id": 93,
            "name": "조소과",
            "college": 23
        },
        {
            "id": 121,
            "name": "동양화과",
            "college": 23
        },
        {
            "id": 122,
            "name": "서양화과",
            "college": 23
        },
        {
            "id": 123,
            "name": "디자인학부",
            "college": 23
        }
    ],
    "name": "미술대학"
}
```
