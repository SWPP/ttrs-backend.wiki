Property | Description | Note
----------- | -------------- | ------------------------------
id | The default Django unique identifier
code | The unique identifier of *Seoul National University*
name | The name of the course
type | The type of the course | One of '교양', '전필', '전선', '일선' or '교직'
field | The field of the course whose type is '교양'
grade | The targeted university year
credit | The number of credits of the course
college | The college which created the course
department | The department which created the course
major | The major which created the course

----------------------------------------------------------------------------------------------------------------
# List Resource
```
/ttrs/courses/
```
## Permissions
**Authenticated** user only

## GET
Returns a list of all courses

### Request & Response Example
**Success** with no params
```json
GET /ttrs/courses/
```
```json
HTTP 200 OK
[
    {
        "id": 1,
        "code": "L0441.000100",
        "name": "핀란드어 1",
        "type": "교양",
        "field": null,
        "grade": 1,
        "credit": 3,
        "college": 1,
        "department": 1,
        "major": null
    },
    {
        "id": 2,
        "code": "L0441.000200",
        "name": "히브리어 1",
        "type": "교양",
        "field": null,
        "grade": 1,
        "credit": 3,
        "college": 1,
        "department": 1,
        "major": null
    },
    ...
]
```

**Success** with a param
```json
GET /ttrs/courses/?credit=10
```
```json
HTTP 200 OK
[
    {
        "id": 1767,
        "code": "801.301B",
        "name": "내과학 및 실습",
        "type": "전필",
        "field": null,
        "grade": 3,
        "credit": 10,
        "college": 14,
        "department": 61,
        "major": null
    }
]
```

**Error**: Invalid params
```json
GET /ttrs/courses/?department__ndame=eifw&null=3r2&name=23f&department=eif&credit=1d
```
```json
HTTP 400 Bad Request
{
    "department=eif": [
        "invalid literal for int() with base 10: 'eif'"
    ],
    "null=3r2": [
        "Cannot resolve keyword 'null' into field. Choices are: code, college, college_id, credit, department, department_id, field, grade, id, lectures, major, major_id, name, student, type"
    ],
    "credit=1d": [
        "invalid literal for int() with base 10: '1d'"
    ],
    "department__ndame=eifw": [
        "Related Field got invalid lookup: ndame"
    ]
}
```

-------------------------------------------------------------------------------------------------------------------
# Instance Resource

```
/ttrs/courses/<int:course_id>/
```

## Permissions
**Authenticated** user only

## GET
Returns the course

### Request & Response Example
**Success**
```json
GET /ttrs/courses/192/
```
```json
HTTP 200 OK
{
    "id": 192,
    "code": "M1923.004500",
    "name": "인체해부학",
    "type": "전필",
    "field": null,
    "grade": 1,
    "credit": 5,
    "college": 14,
    "department": 61,
    "major": null
}
```
