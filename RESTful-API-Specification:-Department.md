Property | Description | Note
----------- | -------------- | ------------------------------
id | The default Django unique identifier
name | The name of the department
college | The college which the department belongs to
majors | The majors which belong to the department

----------------------------------------------------------------------------------------------------------------
# List Resource
```
/ttrs/departments/
```
## Permissions
**Authenticated** user only

## GET
Returns a list of all departments with the name and college

### Request & Response Example
**Success**
```json
GET /ttrs/departments/
```
```json
HTTP 200 OK
Allow: GET, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

[
    {
        "id": 1,
        "majors": [
            {
                "id": 44,
                "college": 1,
                "name": "연합전공 영상매체예술",
                "department": 1
            }
        ],
        "name": "조소과",
        "college": 1
    },
    {
        "id": 2,
        "majors": [],
        "name": "국악과",
        "college": 2
    },
    ...
]
```

-------------------------------------------------------------------------------------------------------------------
# Detail Resource

```
/ttrs/departments/<int:department_id>/
```

## Permissions
**Authenticated** user only

## GET
Returns the department with the majors

### Request & Response Example
**Success**
```json
GET /ttrs/departments/1/
```
```json
HTTP 200 OK
Allow: GET, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "id": 1,
    "majors": [
        {
            "id": 44,
            "college": 1,
            "name": "연합전공 영상매체예술",
            "department": 1
        }
    ],
    "name": "조소과",
    "college": 1
}
```
