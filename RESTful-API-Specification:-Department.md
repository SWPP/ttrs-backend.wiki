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
        "id": 93,
        "name": "조소과",
        "college": 23
    },
    {
        "id": 94,
        "name": "국악과",
        "college": 24
    },
    {
        "id": 95,
        "name": "영어영문학과",
        "college": 25
    },
    ...
]
```

-------------------------------------------------------------------------------------------------------------------
# Instance Resource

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
GET /ttrs/departments/133/
```
```json
HTTP 200 OK
Allow: GET, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "id": 133,
    "majors": [
        {
            "id": 68,
            "college": 31,
            "name": "기계공학전공",
            "department": 133
        },
        {
            "id": 69,
            "college": 31,
            "name": "우주항공공학전공",
            "department": 133
        }
    ],
    "name": "기계항공공학부",
    "college": 31
}
```
