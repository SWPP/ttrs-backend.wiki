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
**Allow Any** user

## GET
Returns a list of all colleges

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

**Success** with a param
```json
GET /ttrs/colleges/?name=공과대학
```
```json
HTTP 200 OK
Allow: GET, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

[
    {
        "id": 8,
        "departments": [
            {
                "id": 33,
                "majors": [],
                "name": "전기·정보공학부",
                "college": 8
            },
            {
                "id": 44,
                "majors": [],
                "name": "컴퓨터공학부",
                "college": 8
            },
            {
                "id": 45,
                "majors": [],
                "name": "조선해양공학과",
                "college": 8
            },
            {
                "id": 46,
                "majors": [
                    {
                        "id": 12,
                        "college": 8,
                        "name": "우주항공공학전공",
                        "department": 46
                    },
                    {
                        "id": 13,
                        "college": 8,
                        "name": "기계공학전공",
                        "department": 46
                    }
                ],
                "name": "기계항공공학부",
                "college": 8
            },
            {
                "id": 47,
                "majors": [],
                "name": "건설환경공학부",
                "college": 8
            },
            {
                "id": 48,
                "majors": [],
                "name": "원자핵공학과",
                "college": 8
            },
            {
                "id": 49,
                "majors": [],
                "name": "에너지자원공학과",
                "college": 8
            },
            {
                "id": 50,
                "majors": [
                    {
                        "id": 23,
                        "college": 8,
                        "name": "연합전공 기술경영",
                        "department": 50
                    },
                    {
                        "id": 57,
                        "college": 8,
                        "name": "산업공학전공",
                        "department": 50
                    }
                ],
                "name": "산업공학과",
                "college": 8
            },
            {
                "id": 69,
                "majors": [],
                "name": "협동과정 기술경영·경제·정책전공",
                "college": 8
            },
            {
                "id": 71,
                "majors": [
                    {
                        "id": 26,
                        "college": 8,
                        "name": "건축학과 건축학전공(5년제)",
                        "department": 71
                    },
                    {
                        "id": 27,
                        "college": 8,
                        "name": "건축학과 건축공학전공",
                        "department": 71
                    }
                ],
                "name": "건축학과",
                "college": 8
            },
            {
                "id": 78,
                "majors": [],
                "name": "재료공학부",
                "college": 8
            },
            {
                "id": 79,
                "majors": [],
                "name": "화학생물공학부",
                "college": 8
            }
        ],
        "name": "공과대학"
    }
]
```

-------------------------------------------------------------------------------------------------------------------
**To be deleted...**
# Detail Resource

```
/ttrs/colleges/<int:college_id>/
```

## Permissions
**Allow Any** user

## GET
Returns the course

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
