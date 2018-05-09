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
        "id": 1,
        "departments": [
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
                "id": 31,
                "majors": [],
                "name": "서양화과",
                "college": 1
            },
            {
                "id": 32,
                "majors": [
                    {
                        "id": 8,
                        "college": 1,
                        "name": "디자인전공",
                        "department": 32
                    },
                    {
                        "id": 9,
                        "college": 1,
                        "name": "공예전공",
                        "department": 32
                    },
                    {
                        "id": 48,
                        "college": 1,
                        "name": "연계전공 통합창의디자인",
                        "department": 32
                    }
                ],
                "name": "디자인학부",
                "college": 1
            },
            {
                "id": 73,
                "majors": [],
                "name": "동양화과",
                "college": 1
            }
        ],
        "name": "미술대학"
    },
    {
        "id": 2,
        "departments": [
            {
                "id": 2,
                "majors": [],
                "name": "국악과",
                "college": 2
            },
            {
                "id": 33,
                "majors": [
                    {
                        "id": 10,
                        "college": 2,
                        "name": "작곡전공",
                        "department": 33
                    },
                    {
                        "id": 45,
                        "college": 2,
                        "name": "이론전공",
                        "department": 33
                    }
                ],
                "name": "작곡과",
                "college": 2
            },
            {
                "id": 34,
                "majors": [
                    {
                        "id": 11,
                        "college": 2,
                        "name": "피아노전공",
                        "department": 34
                    },
                    {
                        "id": 13,
                        "college": 2,
                        "name": "현악전공",
                        "department": 34
                    },
                    {
                        "id": 14,
                        "college": 2,
                        "name": "관악전공",
                        "department": 34
                    }
                ],
                "name": "기악과",
                "college": 2
            },
            {
                "id": 46,
                "majors": [],
                "name": "성악과",
                "college": 2
            }
        ],
        "name": "음악대학"
    },
    ...
]
```

-------------------------------------------------------------------------------------------------------------------
# Detail Resource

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
    "id": 1,
    "departments": [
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
            "id": 31,
            "majors": [],
            "name": "서양화과",
            "college": 1
        },
        {
            "id": 32,
            "majors": [
                {
                    "id": 8,
                    "college": 1,
                    "name": "디자인전공",
                    "department": 32
                },
                {
                    "id": 9,
                    "college": 1,
                    "name": "공예전공",
                    "department": 32
                },
                {
                    "id": 48,
                    "college": 1,
                    "name": "연계전공 통합창의디자인",
                    "department": 32
                }
            ],
            "name": "디자인학부",
            "college": 1
        },
        {
            "id": 73,
            "majors": [],
            "name": "동양화과",
            "college": 1
        }
    ],
    "name": "미술대학"
}
```
