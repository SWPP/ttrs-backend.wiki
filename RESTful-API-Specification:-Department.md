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
**Allow Any** user

## GET
Returns a list of all departments with the name and college

### Request & Response Example
**Success** with no param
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

**Success** with a param
```json

```
```json
HTTP 200 OK
Allow: GET, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept
GET /ttrs/departments/?name__contains=문학
[
    {
        "id": 1,
        "majors": [
            {
                "id": 52,
                "college": 1,
                "name": "연계전공 고전문헌학",
                "department": 1
            }
        ],
        "name": "국어국문학과",
        "college": 1
    },
    {
        "id": 3,
        "majors": [
            {
                "id": 53,
                "college": 1,
                "name": "연계전공 미국학",
                "department": 3
            }
        ],
        "name": "영어영문학과",
        "college": 1
    },
    {
        "id": 4,
        "majors": [],
        "name": "중어중문학과",
        "college": 1
    },
    {
        "id": 5,
        "majors": [],
        "name": "불어불문학과",
        "college": 1
    },
    {
        "id": 6,
        "majors": [],
        "name": "독어독문학과",
        "college": 1
    },
    {
        "id": 7,
        "majors": [
            {
                "id": 54,
                "college": 1,
                "name": "연계전공 러시아학",
                "department": 7
            }
        ],
        "name": "노어노문학과",
        "college": 1
    },
    {
        "id": 8,
        "majors": [
            {
                "id": 55,
                "college": 1,
                "name": "연계전공 라틴아메리카학",
                "department": 8
            }
        ],
        "name": "서어서문학과",
        "college": 1
    },
    {
        "id": 13,
        "majors": [
            {
                "id": 1,
                "college": 3,
                "name": "물리학전공",
                "department": 13
            },
            {
                "id": 11,
                "college": 3,
                "name": "천문학전공",
                "department": 13
            }
        ],
        "name": "물리·천문학부",
        "college": 3
    },
    {
        "id": 15,
        "majors": [
            {
                "id": 2,
                "college": 1,
                "name": "비교문학전공",
                "department": 15
            }
        ],
        "name": "협동과정 비교문학전공",
        "college": 1
    }
]
```

-------------------------------------------------------------------------------------------------------------------
To be deleted....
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
